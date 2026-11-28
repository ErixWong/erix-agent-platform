# 契约

本文规定 HTTP 面、SSE 事件、session 状态、工具回路、授权、数据模型与安全语义。
**所有接口都由本平台实现；本文不是对现存 API 的描述。**

## 1. 对外 API

三档凭证，各有作用域，互不替代：

- **管理面**：平台登录会话（cookie + CSRF 防护）。建场景、轮换凭证、看历史。
- **场景凭证**（长期，`Authorization: Bearer <credential>`）：绑定**一个 agent**。
  只用于「动作类」请求——建 session、追加消息、abort、resume。服务端校验凭证 ↔ `agent_id` 一致。
- **会话票据**（短期，建 session 时返回）：绑定**一个 session**，分钟级有效。
  只用于「流与回传」——`GET /events`、`POST /tool-response/{tool_call_id}`。
  `EventSource` 不能带自定义 header，所以票据允许放 query（`?token=`）。

为什么分两档：场景凭证泄漏 = 该场景下所有 session 都能被读写；会话票据泄漏只影响一个 session，
且几分钟后失效。**工具结果回传是写入语义，所以用短票据，不用长期凭证。**

### 管理面

| 方法 | 路径 | 用途 |
|---|---|---|
| POST | `/v1/agents` | 创建场景（名称、模型、系统提示词、IP 白名单、额度），返回凭证一次 |
| GET | `/v1/agents` | 列出当前账号的场景 |
| POST | `/v1/agents/{agent_id}/rotate-credential` | 轮换凭证，旧凭证立即失效 |
| GET | `/v1/agents/{agent_id}/sessions` | 分页列出该场景的 session（admin console 用） |

### 场景面

| 凭证 | 方法 | 路径 | 用途 |
|---|---|---|---|
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions` | 建 session 并跑第一个 run；响应含会话票据 |
| 场景凭证 | GET | `/v1/a/{agent_id}/sessions/{sid}` | 读 session、当前 run 与终局摘要 |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/messages` | 追加一条用户消息并起新 run |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/abort` | 中止当前 run |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/resume` | 恢复 `paused` 的 run |
| 会话票据 | GET | `/v1/a/{agent_id}/sessions/{sid}/events` | **SSE**，支持游标续读 |
| 会话票据 | POST | `/v1/a/{agent_id}/sessions/{sid}/tool-response/{tool_call_id}` | 交回工具执行结果 |
| 无 | GET | `/healthz` | 存活探针（不鉴权，只回进程状态） |

**消费者面一律 HTTP + SSE，不开 WebSocket。** 上行动作都是普通 POST；下行是一条响应体不结束的
GET，靠 chunked 传输逐帧下发。依据：消费方可能是握不住长 socket 的 serverless，
且 SSE 自带 `Last-Event-ID` 续读。

### 请求与响应

建 session：

```json
POST /v1/a/{agent_id}/sessions
{ "text": "首条消息", "tools": [ /* 本 run 可用的工具定义 */ ] }
→ 202 { "session_id", "run_id", "state", "event_cursor",
         "session_token", "token_expires_at" }
```

追加消息：

```json
POST /v1/a/{agent_id}/sessions/{sid}/messages
{ "text": "…", "tools": [ /* 本 run 的工具定义，必传 */ ], "message_id": "调用方稳定 ID" }
→ 202 { "message_id", "run_id", "state" }
```

- `tools` **每次必传**。它不是"增量对话"的一部分，是这个 run 的能力声明；不传就没法确定工具面。
- `tools` 在 session 创建时的那一份**只属于第一个 run**，不写进 session。
- `message_id` 由调用方给，稳定绑定幂等键；缺省时平台生成并回传。
- **`message_id` 与 `Idempotency-Key` 同时出现且不相等时，一律 `400 invalid_request`**——
  不接受两个身份同时声明。只给 header 时，平台生成 `message_id` 并在响应里回传。

### 幂等

除 SSE 与读接口外，所有 POST 必须带 `Idempotency-Key`。作用域是
**owner、HTTP 方法、路由模板、key**（四元组）。平台持久化 payload hash、状态码与响应体。
同 key 同 payload → 重放原响应；同 key 异 payload → `409 idempotency_conflict`。

建 session 的重放返回原 `session_id` 与 `run_id`，不再排一次任务。
追加消息的 key 同时成为 `message_id`；消息入库、幂等记录、run 入队在同一事务提交。

`idempotency_records` 按 `expires_at` 过期清理（见 §5）。

### 错误信封

所有非 2xx 用同一信封；`details` 不含密钥、原始凭证或未授权的工具参数。

```json
{ "error": { "code": "scope_denied", "message": "…", "retryable": false,
             "request_id": "req_…", "details": {} } }
```

稳定 code：`invalid_request`、`unauthorized`、`scope_denied`、`not_found`、`conflict`、
`idempotency_conflict`、`payload_too_large`、`quota_exceeded`、`rate_limited`、
`run_terminal`、`retry_exhausted`、`internal_error`。

**传输失败不得返回成功形状的空结果。**

## 2. session 状态机

状态是 **session 当前 run 的投影**。session 自身不存第二份状态，只存 `current_run_id`。
每次迁移先提交数据库与事件账本，再发 SSE。

七个状态：`queued` · `running` · `waiting_tool` · `paused` · `completed` · `failed` · `aborted`

### queued

- 进入：建 session、追加消息、显式 resume 的事务提交后。
- 退出：worker 领取 → `running`；abort → `aborted`；不可恢复输入错误 → `failed`。
- 掉线：客户端断流不影响队列。

### running

- 进入：worker 取得该 run 并启动引擎。
- 退出：等工具 → `waiting_tool`；正常终局 → `completed`；异常 → `failed`；
  abort → `aborted`；超预算 → `paused`。
- 掉线：SSE 断开**不取消 run**；worker 失联由 reaper 用同一 `run_id` 从账本 resume。

### waiting_tool

- 进入：平台校验工具面后写入 `tool_calls` 的 `pending` 行，并把 `tool.call` 推到活动 SSE。
- 退出：结果入账 → `running`；等待超时 → `paused`；工具报错 → 由引擎决定 `running` 或 `failed`；
  abort → `aborted`。
- 掉线：SSE 断开不推断工具未执行；重连补发 `tool.call`（调用方按 `tool_call_id` 去重）。
- **一个 session 同时只有一条活动 SSE 接收 `tool.call`**，其余为只读观察者。

### paused

- 进入：工具等待超时、超预算、或可恢复故障。
- 退出：`POST .../resume` → `queued`；abort → `aborted`。**不自动恢复。**
- 掉线：保持 `paused`；不占 worker、不占内存。

### completed

- 进入：引擎成功终局且 transcript/usage 已提交。
- 退出：追加新消息后起**新 run** → `queued`（本 run 保持终局）。

### failed

- 进入：不可恢复的模型、工具、持久化或协议错误。
- 退出：新消息起新 run。可恢复故障只有明确分类后才允许 resume。

### aborted

- 进入：有权调用者 abort，或凭证撤销传播，或**新消息隐式打断**。
- 退出：本 run 终态；新消息起新 run。
- **若 abort 时有已派发的工具调用**：`tool_calls` 记 `aborted_after_dispatch` 并写审计；
  迟到的 `tool-response` → `409 run_terminal`。

## 3. 工具回路协议

### SSE

`GET .../events` 返回 `text/event-stream`。每事件有 session 内单调递增的 `seq`；
`id` 用事件 ID，重连以 `Last-Event-ID` 或 `?after=` 续读。**服务端先写事件账本再发送。**

| `event:` | 载荷要点 |
|---|---|
| `session.accepted` | 建 session / 追加消息入队完成 |
| `run.started` | worker 领取成功 |
| `text.delta` | 文本增量 |
| `reasoning.delta` | 推理增量（可关） |
| `tool.call` | `tool_call_id`、`name`、`input`、`timeout_ms` |
| `tool.result` | `tool_call_id`、`ok`、摘要 |
| `tool.call.expired` | 等待超时 |
| `usage` | 按 run 累计 |
| `run.state` | 状态迁移 |
| `run.completed` / `run.failed` / `run.aborted` | 终局 |
| `stream.error` | 建流后的错误，随后关闭 |
| `stream.reset` | 游标过期，附当前快照引用 |
| `stream.superseded` | 活动资格被新连接取代；本连接降为只读观察者 |

转发与续读判据：

- 每一帧写完立即 flush；不得整块缓冲。
- 平台周期发注释行作心跳，周期由现测的最短空闲超时推导，**不写常数**。
- 断线重连按 `seq` 续读，不依赖任何一条 socket 活着；**补发与实时必须无缝**
  （先订阅后回放，用 `seq` 去重）。
- 游标过期 → 发 `stream.reset` + 快照引用，不让调用方猜是丢帧还是缺号。
- 浏览器关闭后的命要显式选定：默认**不**传播 abort（session 仍可续读），
  由调用方显式 `abort` 或发新消息打断。

### 工具结果回传

```json
POST /v1/a/{agent_id}/sessions/{sid}/tool-response/{tool_call_id}
{ "ok": true, "content": "…" }
或
{ "ok": false, "error": { "code": "tool_unavailable", "message": "…", "retryable": false } }
```

**幂等键 `(run_id, tool_call_id)`**：

| 当前状态 | 行为 |
|---|---|
| `completed` | 返回原结果，**不重复触发**引擎 |
| `pending` | 接受、标记 `completed`、触发后续 |
| 不存在 | `404` |
| `expired`（run 仍 `paused`） | 接受补交：`expired → completed`，记 `recovered_at` 与审计 |
| `expired` / `aborted_after_dispatch` / run 已终局 | `409 run_terminal` |
| 同 `tool_call_id` 并发两个不同 payload | 条件更新决胜负（见下），后到者 `409 conflict` |

**`tool_call_id` 的定义**：它就是 `tool_calls.id`（平台生成的 `tcl_…`），不是引擎的 tool_use id。
引擎那个 id 单独存 `engine_tool_id` 列，唯一键是 `(run_id, engine_tool_id)`。
SSE 的 `tool.call` 发的是 `tool_call_id`；调用方只看到这一个，不需要知道引擎 id。

**resume 重放时必须复用同一个 `tool_call_id`。** 引擎重放同一个 `engine_tool_id` 时，
平台**不得**新插一行、**不得**新生成 `tool_call_id`——按 `(run_id, engine_tool_id)` 命中已有行
并复用它的 `id`。否则调用方拿不到稳定标识，就无法用它做业务侧幂等。

**`paused` 后允许补交。** `expired` 不是终态：若 run 仍处于 `paused`，同一 `tool_call_id` 的
`tool-response` **接受**（`expired → completed`，记 `recovered_at` 与审计），之后可 `resume`。
run 已终态则仍 `409 run_terminal`。

**责任边界（重要）**：**防重复副作用是调用方的事，不是平台的。** 调用方用 `tool_call_id` 作为
业务侧幂等键、在事务开始前检查业务状态，这跟有没有 AI 无关。平台只负责三件：给出稳定的
`tool_call_id`、把未知结果如实记成 `expired`、留一个补交回填的口。
平台**不**承诺、也不试图保证外部副作用只发生一次。

**没有 `issued` 状态**：没有租约就没有「已派发但未结算」这一态，`pending` 就是等结果。

**不需要 lease / fencing token / epoch。** 只有一个等待者，幂等键足以定性。

### 工具等待上限

引擎对工具执行**不施加任何超时**（它的 silence 超时只作用于 provider 流），所以上限必须平台给。
但**不能用「让 `executeTool` 抛超时错误」来实现**：引擎把非 abort 的抛错归一成 `is_error: true`
的工具结果，然后**继续下一轮**——那是一次工具失败，不是暂停，数据库里的 `paused` 会和引擎分叉。

正确做法，顺序不能换：

1. `tool_calls` 记 `expired`。
2. 平台写 `runs.state = paused`（数据库是真相）。
3. 用**专用原因**中止引擎的 abort signal；引擎的 termination 由平台归到 `paused`，
   不记 `failed` / `aborted`。推 `tool.call.expired`。

- 默认 `30s`；工具定义可声明 `timeoutMs` 覆盖；平台取 `min(声明值, 平台硬上限)`。
- **不接受模型在调用参数里指定超时。**

### 三个写入者的线性化点

`tool-response`、超时、abort 可能同时到。唯一规则：

> **用 `UPDATE tool_calls SET state = ? WHERE id = ? AND state = 'pending'` 的条件更新决胜负。**

影响行数为 1 者胜；为 0 者读当前状态返回（`completed` → 原结果；`expired` /
`aborted_after_dispatch` → `409 run_terminal`）。状态迁移是单向的
（`pending → completed | expired | aborted_after_dispatch`），**唯一例外**是 run 仍 `paused` 时
允许 `expired → completed`（补交），该例外在 run 终态后失效。

### 崩溃恢复的重放策略

工具定义上写 `replay: "safe" | "unsafe"`，**省略即 `unsafe`**。
引擎的 `replayPolicy` 默认就是 `per-tool-declaration`（源码事实）；平台显式写一遍，
是不让将来的默认值变化带走行为。配置位置是 `config.run.replayPolicy`——
**顶层拼法会被引擎的名称门禁拒绝**。

`unsafe` 的工具在 resume 时**不重跑**：模型收到的是 `is_error: true` 的 `tool_result` 正文
（“was interrupted before it could run / 不要盲目重发”），**不是**某个结构化字段。
`erix.executionStatus: "interrupted"` 是引擎内部事实，`onWire: false`，模型看不到它。
所以验收要看「引擎是否重新调用了 executeTool」与「模型收到的正文」，不要断言某个字段名。

### 新 run 起跑前的必做一步

起新 run 前，平台必须调引擎的 `appendUserTurn(store, { key, text, messageId })`：
它幂等预写用户轮，并尝试结清尾部悬空的 `tool_use`。返回值的 `unsettledToolUses` 只有
`settled` / `refused` 两种，`refused` 带 `reason`（宿主缺 `loadRawRows` 时为 `ledger_probe_absent`）。

**`refused` 不得被忽略**：此时不得把这份历史送进新的 provider 请求，run 直接进 `failed`
并写明原因。它只针对「尾部存在未结清 `tool_use`」这一形状，不是无条件的兜底。

### 活动 SSE 的转移

「只有一条活动连接收 `tool.call`」靠 `(session_id, connection_epoch)` 实现：平台每次发放活动
资格时把 epoch 加一。旧连接收到 `stream.superseded` 后降为**只读观察者**（不再收新 `tool.call`，
仍可收已发生事件），并在 30s 内关闭。

重连时按 `Last-Event-ID` 补发；若补发区间里有未结算的 `tool.call`，**只发给新的活动连接**。
网络分区下两条连接都看起来活着时，以 epoch 大的为准——这是唯一的判定依据，不看「谁先连上」。

### 错误分类

工具业务失败（`ok: false` + `code`）与传输失败（连不上、超时、5xx）必须分开：
前者作为工具结果交给模型，后者按平台错误码处理并在 `tool_calls.error_code` 留痕。
**传输失败不得伪装成成功形状的空结果。**

## 4. 授权与配额

### 工具面

模型可见的工具集合 = **调用方本次传入的 `tools`**，经服务端裁剪：

- 名称与 schema 校验（拒绝空名、超长、非法 JSON Schema）。
- 单 run 工具数量上限。
- 单次 `input` 与单次 `result` 字节上限（见配额）。
- 未通过裁剪的工具**不得**送进引擎的工具定义，也不依赖模型自行守约。

平台不维护 allowlist：工具由调用方提供、也在调用方执行，平台没有越权对象。
平台维护的是**配额**，不是授权。

### 配额

| 维度 | 计量 | 超限 |
|---|---|---|
| 模型额度 | 委托模型网关（`max_budget` + `budget_duration`），库存真相 | `quota_exceeded`，run 进 `paused` |
| 请求次数 | 每凭证的 API 请求数 | `rate_limited` |
| 字节 | 请求体、`tools` 定义、工具结果、SSE 事件累计 | `payload_too_large` / `quota_exceeded` |

预算耗尽转 `paused` 或 `failed` 由场景配置决定；**不得静默截断后报告完整成功**。

### 凭证撤销

1. 事务把凭证标 `revoked` 并写审计。
2. 查出该凭证绑定的非终态 session，写 `abort_requested`。
3. 唤醒 worker；worker 在每轮与工具派发前检查凭证状态。
4. 已开 SSE 收到 `run.aborted` 后关闭；失联 worker 由 reaper 终结。
5. 撤销后的 `tool-response` → `401`。

## 5. 数据模型

所有实体以单一字符串主键存储，DDL 用 `VARCHAR(32)`；禁止自增主键加业务串。
时间字段由应用写 UTC，DDL 不写 `DEFAULT CURRENT_TIMESTAMP`。
ID 生成与单调性按全局 ID 约定（参考实现与单测判据见该约定的权威文档）。

**10 张表**：

| 表 | 字段 |
|---|---|
| `users` | id、email、status、created_at、updated_at |
| `agents` | id、owner_id、name、model、system_prompt、endpoint_slug、credential_hash、ip_allowlist_json、budget_usd、budget_period、gateway_key_ref、status、created_at、updated_at |
| `sessions` | id、agent_id、owner_id、agent_snapshot_json、state、current_run_id、created_at、updated_at |
| `runs` | id、session_id、seq、state、tools_snapshot_json、engine_state_json、token_count、attempt、worker_id、heartbeat_at、started_at、ended_at、created_at |
| `session_messages` | id、session_id、run_id、seq、role、body_ref、created_at |
| `transcript_entries` | id、session_id、run_id、seq、payload_json、created_at |
| `session_events` | id、session_id、run_id、seq、event、payload_json、created_at |
| `tool_calls` | id、run_id、session_id、engine_tool_id、name、input_ref、state、result_ref、result_bytes、error_code、created_at、settled_at、recovered_at |
| `idempotency_records` | id、owner_id、method、route、key、payload_hash、status_code、response_json、created_at、expires_at |
| `audit_records` | id、actor_id、owner_id、agent_id、session_id、run_id、tool_call_id、action、request_id、ip、bytes、truncated、duration_ms、outcome、error_code、created_at |

状态取值：`users` = active/disabled；`agents` = active/disabled；
`sessions` 与 `runs` 用 §2 的七态；`tool_calls` = pending/completed/expired/failed/
aborted_after_dispatch；`idempotency_records` = in_progress/completed/failed。

### `store` 实现要求

引擎只强制两个方法：`appendRound`、`load`。但**本平台承诺崩溃中途恢复**，所以必须额外实现
引擎的可选 run-state 能力：`saveRunState`、`loadRunState`、`markRunState`。缺这三个，引擎只能
恢复 transcript、回不到崩溃点——「reaper + resume 不丢数据」就不成立。

映射：`runs.engine_state_json` 承载 `saveRunState` 的结构化快照（有序列化上限，超限要截断并标
`truncated`），`runs.state` 承载 `markRunState` 的终态，`loadRunState` 从这两列重建。
开启 `partialPersistence` 时另需 `appendRecoveryRow` / `listRecoveryRows`。

### 唯一约束与索引（**每个被索引的列都必须出现在上表字段里**）

- `users(email)` 唯一。
- `agents(owner_id, status)`；`agents(endpoint_slug)` 唯一；`agents(credential_hash)` 唯一。
- `sessions(agent_id, created_at, id)`；`sessions(owner_id, created_at, id)`；`sessions(state)`。
- `runs(session_id, seq)` 唯一；`runs(state, heartbeat_at)`（reaper 判死扫描）；
  `runs(state)`。
- `session_messages(session_id, seq)` 唯一；`session_messages(run_id)`。
- `transcript_entries(session_id, seq)` 唯一；`transcript_entries(run_id, seq)`。
- `session_events(session_id, seq)` 唯一（`seq` 即 SSE 游标）。
- `tool_calls(run_id, engine_tool_id)` 唯一；`tool_calls(session_id, state)`。
- `idempotency_records(owner_id, method, route, key)` 唯一；`idempotency_records(expires_at)`。
- `audit_records(owner_id, created_at)`；`audit_records(session_id, created_at)`；
  `audit_records(request_id)`。

所有表的主键与外键都是 `VARCHAR(32)`。`seq` 是会话内序号，不作主键。

**与模型网关的库关系**：同实例、**不同 database、不同角色**。本节的 10 张表全部属于平台库；
网关的 key、花费、团队表不属于本平台，**不得**在平台迁移里引用、外连或 JOIN。
需要额度/花费时读网关的管理 API，不读它的表。详见 `DESIGN.md` §7。

### ID 前缀登记

| 实体 | 前缀 | 实体 | 前缀 |
|---|---|---|---|
| users | `usr` | agents | `agt` |
| sessions | `ses` | runs | `run` |
| session_messages | `msg` | transcript_entries | `trn` |
| session_events | `evt` | tool_calls | `tcl` |
| idempotency_records | `idem` | audit_records | `aud` |

新增实体前先在本表登记。

## 6. 安全

### 凭证

- 平台只存 `credential_hash`（HMAC-SHA-256 + 服务端 pepper）；明文创建时仅回显一次。
- 校验用常量时间比较；pepper 支持轮换。pepper 的存放与轮换流程按全局凭据约定执行。
- `ip_allowlist_json` 是**可选的加分项**，不是唯一门槛：NAT、云出口、IPv6 轮换会让来源 IP
  不稳定，只用于收紧而不是用于放行。

### 撤销传播

见 §4。撤销判据：在工具等待期间撤销凭证，断言 session 进 `aborted`、迟到的
`tool-response` 被拒、后续请求为 `401`。

### 审计字段

每条审计包含：谁发起（`actor_id`）、以谁的身份（`owner_id`）、哪个场景/会话/run/工具
（`agent_id` / `session_id` / `run_id` / `tool_call_id`）、动作、请求/结果字节数、
是否截断、耗时、结局、错误码、`request_id`、来源 IP、`created_at`。
敏感正文只存受控引用或 hash。

### 已知边界

- **两档凭证的泄漏后果不同**：场景凭证泄漏 = 该 agent 下**所有** session 可读写，需
  `rotate-credential` 立即止血；会话票据泄漏只影响**一个** session，且几分钟后自动失效。
  这也是为什么工具结果回传用短票据。
- 平台不执行调用方代码，因此不存在平台侧代码注入面；风险集中在工具参数与返回内容的
  大小、形状与传输失败分类上。
