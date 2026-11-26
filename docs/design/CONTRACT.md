# 契约

本文规定 HTTP 面、SSE 事件、session 状态、工具回路、授权、数据模型与安全语义。
**所有接口都由本平台实现；本文不是对现存 API 的描述。**

## 1. 对外 API

两套凭证，互不替代：

- **管理面**：平台登录会话（cookie + CSRF 防护）。用户在这里建场景、看历史。
- **场景面**：agent 凭证（`Authorization: Bearer <credential>`）。调用方用它在**一个场景内**工作。

凭证绑定 agent：场景面的每个请求路径都带 `agent_id`，服务端校验「凭证 ↔ agent_id」一致，
不做跨场景推导。

### 管理面

| 方法 | 路径 | 用途 |
|---|---|---|
| POST | `/v1/agents` | 创建场景（名称、模型、系统提示词、IP 白名单、额度），返回凭证一次 |
| GET | `/v1/agents` | 列出当前账号的场景 |
| POST | `/v1/agents/{agent_id}/rotate-credential` | 轮换凭证，旧凭证立即失效 |
| GET | `/v1/agents/{agent_id}/sessions` | 分页列出该场景的 session（admin console 用） |

### 场景面

| 方法 | 路径 | 用途 |
|---|---|---|
| POST | `/v1/a/{agent_id}/sessions` | 建 session 并跑第一个 run |
| GET | `/v1/a/{agent_id}/sessions/{sid}` | 读 session、当前 run 与终局摘要 |
| GET | `/v1/a/{agent_id}/sessions/{sid}/events` | **SSE**，支持游标续读 |
| POST | `/v1/a/{agent_id}/sessions/{sid}/messages` | 追加一条用户消息并起新 run |
| POST | `/v1/a/{agent_id}/sessions/{sid}/tool-response/{tool_call_id}` | 交回工具执行结果 |
| POST | `/v1/a/{agent_id}/sessions/{sid}/abort` | 中止当前 run |
| POST | `/v1/a/{agent_id}/sessions/{sid}/resume` | 恢复 `paused` 的 run |

**消费者面一律 HTTP + SSE，不开 WebSocket。** 上行动作都是普通 POST；下行是一条响应体不结束的
GET，靠 chunked 传输逐帧下发。依据：消费方可能是握不住长 socket 的 serverless，
且 SSE 自带 `Last-Event-ID` 续读。

### 请求与响应

建 session：

```json
POST /v1/a/{agent_id}/sessions
{ "text": "首条消息", "tools": [ /* 本 run 可用的工具定义 */ ] }
→ 202 { "session_id", "run_id", "state", "event_cursor" }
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
`run_terminal`、`internal_error`。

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
| `pending` / `issued` | 接受、标记完成、触发后续 |
| 不存在 | `404` |
| run 已终局 | `409 run_terminal` |
| 同 `tool_call_id` 并发两个不同 payload | 先到者胜，后到者 `409 conflict` |

**不需要 lease / fencing token / epoch。** 只有一个等待者，幂等键足以定性。

### 工具等待上限

平台侧 `executeTool` 用 `Promise.race([等待结果, 超时])`。引擎不对工具执行施加任何超时
（它的 silence 超时只作用于 provider 流），所以这个上限**必须平台给**：

- 默认 `30s`。
- 工具定义可声明 `timeoutMs` 覆盖；平台取 `min(声明值, 平台硬上限)`。
- **不接受模型在调用参数里指定超时。**
- 到点 → `tool_calls` 记 `expired`，run 进 `paused`，推 `tool.call.expired`。

### 崩溃恢复的重放策略

平台设 `replayPolicy: "per-tool-declaration"`。工具定义默认 `replay: "unsafe"`：
resume 时**不重跑**，模型收到 `execution_status: "interrupted"` 与可用输出。
调用方要重放安全的读类工具时显式声明 `replay: "safe"`。

**引擎默认值是 `always-replay`，即默认重跑工具。** 不设这条，一次进程崩溃就重复副作用。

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
| `runs` | id、session_id、seq、state、tools_snapshot_json、token_count、worker_id、heartbeat_at、started_at、ended_at、created_at |
| `session_messages` | id、session_id、run_id、seq、role、body_ref、created_at |
| `transcript_entries` | id、session_id、run_id、seq、payload_json、created_at |
| `session_events` | id、session_id、run_id、seq、event、payload_json、created_at |
| `tool_calls` | id、run_id、session_id、engine_tool_id、name、input_ref、state、result_ref、result_bytes、error_code、issued_at、settled_at、created_at |
| `idempotency_records` | id、owner_id、method、route、key、payload_hash、status_code、response_json、created_at、expires_at |
| `audit_records` | id、actor_id、owner_id、agent_id、session_id、run_id、tool_call_id、action、request_id、ip、bytes、duration_ms、outcome、error_code、created_at |

状态取值：`users` = active/disabled；`agents` = active/disabled；
`sessions` 与 `runs` 用 §2 的七态；`tool_calls` = pending/issued/completed/expired/failed/
aborted_after_dispatch；`idempotency_records` = in_progress/completed/failed。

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

- 场景凭证只对单个 session 有效力，泄漏的后果是「读该 session 事件 + 提交工具结果」，
  不跨 session、不跨场景；`rotate-credential` 立即止血。
- 平台不执行调用方代码，因此不存在平台侧代码注入面；风险集中在工具参数与返回内容的
  大小、形状与传输失败分类上。
