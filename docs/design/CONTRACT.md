# 契约

本文规定 HTTP 面、SSE 事件、session 状态、工具回路、授权、数据模型与安全语义。
**所有接口都由本平台实现；本文不是对现存 API 的描述。**

## 1. 对外 API

三档凭证，各有作用域，互不替代：

- **管理面**：平台登录会话（cookie + CSRF 防护）。建场景、轮换凭证、看历史。
- **场景凭证**（长期，`Authorization: Bearer <credential>`）：绑定**一个 agent**。
  只用于「动作类」请求——建 session、追加消息、abort、resume。服务端校验凭证 ↔ `agent_id` 一致。
- **会话票据**（短期）：绑定**一个 session**，分钟级有效。
  只用于「流与回传」——`GET /events`、`POST /tool-response/{tool_call_id}`。
  `EventSource` 不能带自定义 header，所以票据允许放 query（`?token=`）。

  **没有续票端点。票据过期就是失败**（`401 unauthorized`），调用方自己再取一张。
  取的地方是**每个动作类请求的响应**：建 session、追加消息、abort、resume 成功时都回一张
  新票据。所以只要调用方还在说话，手里总有新鲜票据；停了 8 小时，发一条消息就又拿到一张。

  **一个 session 同时只有一张有效票据。** 票据状态就放在 `runs` 行上（`ticket_hash` /
  `ticket_expires_at` / `ticket_revoked_at`），发新票就是覆盖这三列，旧票自动作废。
  **可以手工吊销**：置 `ticket_revoked_at` 后，该票立即失效——已开的 SSE 断开、`tool-response`
  返回 `401`。**吊销票据不影响 session 本身**（消息照样能用场景凭证发，发了又给一张新票）。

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
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions` | 建 session 并跑第一次回答；响应含会话票据 |
| 场景凭证 | GET | `/v1/a/{agent_id}/sessions/{sid}` | 读 session、本次回答与终局摘要 |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/messages` | 追加一条用户消息并起新的一次执行 |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/abort` | 中止当前这一次回答 |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/resume` | 恢复停着的会话；请求体带 `tools`（用新工具，不取旧快照） |
| 会话票据 | GET | `/v1/a/{agent_id}/sessions/{sid}/events` | **SSE**，支持游标续读 |
| 会话票据 | POST | `/v1/a/{agent_id}/sessions/{sid}/tool-response/{tool_call_id}` | 交回工具执行结果 |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/revoke-ticket` | **吊销当前会话票据**（票据泄漏、浏览器关闭、调用方重启） |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/disable` | **禁用整个会话止血**（疑似攻击、刷额度、工具异常） |
| 场景凭证 | POST | `/v1/a/{agent_id}/sessions/{sid}/enable` | 解禁（只有 owner 或运维能解） |
| 无 | GET | `/healthz` | 存活探针（不鉴权，只回进程状态） |

**`session_id` 与引擎的 `run_id` 是同一个值**：对外一律叫 `session_id`（调用方只认这个词），
库里的列名沿用引擎的 `run_id`（引擎形状如此）。两者不并存、不转换。

**消费者面一律 HTTP + SSE，不开 WebSocket。** 上行动作都是普通 POST；下行是一条响应体不结束的
GET，靠 chunked 传输逐帧下发。依据：消费方可能是握不住长 socket 的 serverless，
且 SSE 自带 `Last-Event-ID` 续读。

### 请求与响应

建 session：

```json
POST /v1/a/{agent_id}/sessions
{ "text": "首条消息", "tools": [ /* 本次可用的工具定义 */ ] }
→ 202 { "session_id", "state", "event_cursor",
         "session_token", "token_expires_at" }
```

追加消息：

```json
POST /v1/a/{agent_id}/sessions/{sid}/messages
{ "text": "…", "tools": [ /* 本次的工具定义，必传 */ ], "message_id": "调用方稳定 ID" }
→ 202 { "message_id", "state", "session_token", "token_expires_at" }
```

- `tools` **每次必传**。它不是"增量对话"的一部分，是这一次回答的能力声明；不传就没法确定工具面。
- `tools` 在 session 创建时的那一份**只属于第一次回答**，不写进 session。
- `message_id` 由调用方给，稳定绑定幂等键；缺省时平台生成并回传。
- **`message_id` 与 `Idempotency-Key` 同时出现且不相等时，一律 `400 invalid_request`**——
  不接受两个身份同时声明。只给 header 时，平台生成 `message_id` 并在响应里回传。

### 幂等

除 SSE 与读接口外，所有 POST 必须带 `Idempotency-Key`。作用域是
**owner、HTTP 方法、路由模板、key**（四元组）。平台持久化 payload hash、状态码与响应体。
同 key 同 payload → 重放原响应；同 key 异 payload → `409 idempotency_conflict`。

建 session 的重放返回原 `session_id`，不再排一次任务。
追加消息的 key 同时成为 `message_id`；消息入库、幂等记录、入队在同一事务提交。

`idempotency_records` 按 `expires_at` 过期清理（见 §5）。

### 错误信封

所有非 2xx 用同一信封；`details` 不含密钥、原始凭证或未授权的工具参数。

```json
{ "error": { "code": "scope_denied", "message": "…", "retryable": false,
             "request_id": "req_…", "details": {} } }
```

稳定 code：`invalid_request`、`unauthorized`、`scope_denied`、`not_found`、`conflict`、
`idempotency_conflict`、`payload_too_large`、`quota_exceeded`、`rate_limited`、
`run_terminal`、`retry_exhausted`、`session_disabled`、`internal_error`。

**传输失败不得返回成功形状的空结果。**

## 2. 会话与调度状态

**会话 = 引擎的 `runs` 一行。** 引擎没有 `status` 列，只有 `termination_reason`
（`NULL` = 没结束，在飞或崩了）与 `verification_status`。轮级同理，只有 `closed_at IS NULL`。

平台**不维护第二套状态机**。`queued` / `running` / `waiting_tool` 全是**内存态**，
不落库——它们回答的是"此刻这个进程在干什么"，进程没了它们就没有意义。

平台只在 `runs` 行上加一列：

| 列 | 取值 | 表达什么 |
|---|---|---|
| `parked_reason` | `NULL` / `tool_timeout` / `quota_exhausted` | **NULL = 没停着**。非空 = 故意停着等外部条件（等调用方补交工具结果、等额度） |

为什么要这一列：进程重启后，reaper 看到 `termination_reason IS NULL` 会直接 resume；
但"等调用方补交"与"该被回收"在引擎的形状里长得一模一样。没有这一列就分不开。

**终局只看引擎**：`termination_reason` 有值即为终局，平台按 `termination_detail` /
`termination_error_code` 分流，不自己判。

**会话终局后再追加消息，由引擎把 `termination_reason` 清回 `NULL`**——这是引擎的职责，
平台不代劳（平台去写引擎的列会跟引擎的状态机打架）。⚠ 这是对引擎的要求，0.34.0 未验证已实现。

| 引擎的 `termination_reason` | 平台怎么呈现 |
|---|---|
| `aborted` | 推 `turn.aborted` |
| `failed` / `persistence_failed` | 推 `turn.failed`，带 `termination_error_code` |
| 其余（`end_turn` / `judge_done` / `no_tool` / `stall` / `max_rounds_cap` / `continuation_exhausted` / `final_guard_unverified` / `budget_below_working_set`） | 推 `turn.completed`，reason 原样带上 |

`verification_status` **单独呈现**，不并进终局：`verified` / `unverified` / `skipped` / `error`
是独立维度（guard 跑没跑过不是任何字段的函数）。


## 3. 工具回路协议

### SSE

`GET .../events` 返回 `text/event-stream`。每事件有 session 内单调递增的 `seq`；
`id` 用事件 ID，重连以 `Last-Event-ID` 或 `?after=` 续读。**服务端先写事件账本再发送。**

| `event:` | 载荷要点 |
|---|---|
| `session.accepted` | 建 session / 追加消息入队完成 |
| `turn.started` | worker 领取成功 |
| `text.delta` | 文本增量 |
| `reasoning.delta` | 推理增量（可关） |
| `tool.call` | `tool_call_id`、`name`、`input`、`timeout_ms` |
| `tool.result` | `tool_call_id`、`ok`、摘要 |
| `tool.call.expired` | 等待超时 |
| `usage` | 按本次执行累计 |
| `turn.state` | 状态迁移 |
| `turn.completed` / `turn.failed` / `turn.aborted` | 终局 |
| `stream.error` | 建流后的错误，随后关闭 |
| `stream.reset` | 游标过期，附当前快照引用 |
| `stream.superseded` | 活动资格被新连接取代；本连接降为只读观察者 |
| `session.disabled` | 账号被禁用，本连接随即关闭 |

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

**幂等键 `(run_id, tool_call_id)`**（`tool_call_id` 由平台生成，见下）：

| 当前状态 | 行为 |
|---|---|
| `completed` | 返回原结果，**不重复触发**引擎 |
| `pending` | 接受、标记 `completed`、触发后续 |
| 不存在 | `404` |
| `expired`（这一次回答仍 `paused`） | 接受补交：`expired → completed`，记 `recovered_at` 与审计 |
| `expired` / `aborted_after_dispatch` / 这一次回答已终局 | `409 run_terminal` |
| 同 `tool_call_id` 并发两个不同 payload | 条件更新决胜负（见下），后到者 `409 conflict` |

**`tool_call_id` 的定义**：它就是 `tool_calls.id`（平台生成的 `tcl_…`），不是引擎的 tool_use id。
引擎那个 id 单独存 `tool_use_id` 列。**唯一键是 `(run_id, round, tool_use_id)`**——引擎代码明写 provider 的 `tool_use.id` 不保证在同一 run 内唯一（issue #284），单靠 `(run_id, tool_use_id)` 会撞；`round` 由引擎经 `executeTool` 的 `context.round` 提供。
SSE 的 `tool.call` 发的是 `tool_call_id`；调用方只看到这一个，不需要知道引擎 id。

**resume 重放时必须复用同一个 `tool_call_id`。** 引擎重放同一个 `tool_use_id`（同一 `round`）时，
平台**不得**新插一行、**不得**新生成 `tool_call_id`——按 `(run_id, round, tool_use_id)` 命中已有行
并复用它的 `id`。否则调用方拿不到稳定标识，就无法用它做业务侧幂等。

**`paused` 后允许补交。** `expired` 不是终态：若 这一次回答仍处于 `paused`，同一 `tool_call_id` 的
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
（`pending → completed | expired | aborted_after_dispatch`），**唯一例外**是 这一次回答仍 `paused` 时
允许 `expired → completed`（补交），该例外在本次终态后失效。

### 崩溃恢复的重放策略

工具定义上写 `replay: "safe" | "unsafe"`，**省略即 `unsafe`**。
引擎的 `replayPolicy` 默认就是 `per-tool-declaration`（源码事实）；平台显式写一遍，
是不让将来的默认值变化带走行为。配置位置是 `config.run.replayPolicy`——
**顶层拼法会被引擎的名称门禁拒绝**。

`unsafe` 的工具在 resume 时**不重跑**：模型收到的是 `is_error: true` 的 `tool_result` 正文
（“was interrupted before it could run / 不要盲目重发”），**不是**某个结构化字段。
`erix.executionStatus: "interrupted"` 是引擎内部事实，`onWire: false`，模型看不到它。
所以验收要看「引擎是否重新调用了 executeTool」与「模型收到的正文」，不要断言某个字段名。

### 每次执行起跑前的必做一步

起一次执行前，平台必须调引擎的 `appendUserTurn(store, { key, text, messageId })`：
它幂等预写用户轮，并尝试结清尾部悬空的 `tool_use`。返回值的 `unsettledToolUses` 只有
`settled` / `refused` 两种，`refused` 带 `reason`（宿主缺 `loadRawRows` 时为 `ledger_probe_absent`）。

**`refused` 不得被忽略**：此时不得把这份历史送进新的 provider 请求，本次执行直接进 `failed`
并写明原因。它只针对「尾部存在未结清 `tool_use`」这一形状，不是无条件的兜底。

### 活动 SSE 的转移

「只有一条活动连接收 `tool.call`」靠 `(run_id, connection_epoch)` 实现：平台每次发放活动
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
- 单次执行的工具数量上限。
- 单次 `input` 与单次 `result` 字节上限（见配额）。
- 未通过裁剪的工具**不得**送进引擎的工具定义，也不依赖模型自行守约。

平台不维护 allowlist：工具由调用方提供、也在调用方执行，平台没有越权对象。
平台维护的是**配额**，不是授权。

### 配额

| 维度 | 计量 | 超限 |
|---|---|---|
| 模型额度 | 委托模型网关（`max_budget` + `budget_duration`），库存真相 | `quota_exceeded`，本次执行进 `paused` |
| 请求次数 | 每凭证的 API 请求数 | `rate_limited` |
| 字节 | 请求体、`tools` 定义、工具结果、SSE 事件累计 | `payload_too_large` / `quota_exceeded` |

预算耗尽转 `paused` 或 `failed` 由场景配置决定；**不得静默截断后报告完整成功**。

### 会话禁用（止血）

**禁用 = 整个会话冻结，不是只废票。** 一旦 `runs.disabled_at` 非空：

1. **不能追加消息**（`403 session_disabled`），因此也**不会发新票据**。
2. 不能 `tool-response`（`403`）、不能 `resume`、不能 `abort`。
3. 已开的 SSE 推 `session.disabled` 后**立即关闭**。
4. 正在跑的调用**立即 abort**（不等下一轮），`termination_reason` 由引擎落 `aborted`。
5. 已发出的票据一并置 `ticket_revoked_at`。

**止血要求"立即"**：禁用时先写内存标记（进程内 registry）+ 落库，再广播中止信号。
只落库不广播，正在跑的会话会继续烧额度直到下一次检查点。

**谁来禁**：场景凭证（调用方自己止血）、运维面（cookie）、**以及平台自动禁用**——见 `DESIGN.md` §9
的告警动作。**谁能解**：只有 owner 或运维；调用方的场景凭证解不了（否则止血无意义）。

`disabled_by` 记三种来源：`owner` / `operator` / `auto:<规则名>`。

### 用户禁用

`users.status = disabled` 时，该用户名下**所有 session 立即不可用**，不是等它下次请求才拒：

1. 事务把 `users.status` 置 `disabled`，写审计。
2. 查出该用户名下所有会话，置 `disabled_at`（与"会话禁用"同一列、同一套语义）
   + 票据全废 + 广播中止信号。
3. 在跑的调用 abort；`runs.termination_reason` 由引擎落 `aborted`。
4. 已开 SSE 推 `session.disabled` 后关闭。
5. 之后所有请求（含 `tool-response`）一律 `401`，重开也不给新票。

**用户禁用是会话级联的，不需要逐个吊销 session**——判据只看 `users.status`。

### 凭证撤销

1. 事务把凭证标 `revoked` 并写审计。
2. 查出该凭证绑定的非终态 session，写 `abort_requested`。
3. 唤醒 worker；worker 在每轮与工具派发前检查凭证状态。
4. 已开 SSE 收到 `turn.aborted` 后关闭；失联 worker 由 reaper 终结。
5. 撤销后的 `tool-response` → `401`。

## 5. 数据模型

**平台就是 `TranscriptStore` 的实现方，所以引擎的五张表就是平台的表。**
引擎的语义原样使用，平台**不重新定义、不另存一份**。

### 引擎的五张表（平台实现，语义照引擎）

| 表 | 一行是什么 | 关键列（以引擎形状为准） |
|---|---|---|
| `runs` | **一段会话**（`run_id` 跨所有消息不变） | `termination_reason` / `termination_detail` / `termination_error_code` / `verification_status` / `verification_reason` / `board` / `created_at` / `updated_at` |
| `rounds` | **一次模型往返** | `round_no`（0 是 seed）/ `provider_stop_reason` / `usage` / `closed_at` |
| `messages` | **一条消息** | `round_no` / `msg_seq` / `caller`（user/assistant/tool/judge/engine）/ `content` / `created_at` |
| `folds` | **一次折叠** | `seq` / `cut_round` / `cut_msg_seq` / `title` / `description` / `tokens_before` / `tokens_after` |
| `notes` | **一条小抄** | `key` / `title` / `content` / `state` / `created_at` / `updated_at` |

主键：`runs(run_id)`、`rounds(run_id, round_no)`、`messages(run_id, round_no, msg_seq)`、
`folds(run_id, seq)`、`notes(run_id, key)`。**顺序靠自然键**，不用全局序号。

⚠ 上表只列**被平台读**的列，完整列集以引擎形状文档为准；索引里用到的其余列只有两类：
上面这行的主键列，与下一张表里平台在 `runs` 行上加的列。

**引擎与平台同库同表**：引擎的五张表就建在平台的库里，平台在自己的 `runs` 行上加列
（不是另建一张表、不是另一个库）。所以下面这些列可以直接加。

### 平台在 `runs` 行上加的列（仍是一行，不是第二套）

| 列 | 用途 |
|---|---|
| `agent_id` / `owner_id` | 归属（平台的概念，引擎不关心） |
| `agent_prompt_hash` | 本次调用用的 system_prompt 的 hash（agent 改了立刻生效，所以审计靠 hash 留痕，不靠快照） |
| `ticket_hash` / `ticket_expires_at` / `ticket_revoked_at` | **唯一一张有效会话票据**的 hash、过期时刻、吊销时刻。发新票 = 覆盖；吊销 = 置 `ticket_revoked_at` |
| `disabled_at` / `disabled_reason` / `disabled_by` | **会话被禁用**的时刻、原因、来源（`owner` / `operator` / `auto:<规则名>`）。非空即冻结，见 §4 |
| `parked_reason` | `NULL` = 没停着；见 §2 |
| `attempt` | reaper 重试次数，上限 3 |
| `worker_id` / `heartbeat_at` | 单实例下 worker 标识；reaper 判死用 |
| `tools_snapshot_json` | **最后一次声明的 tools**，覆盖写。reaper 自动 resume 时用它；**调用方主动 resume 时以请求体里的 `tools` 为准**（用新工具，不用旧快照） |

### 平台独有的表（引擎明确不做）

| 表 | 字段 |
|---|---|
| `users` | `id` / `email` / `status` / `created_at` / `updated_at` |
| `agents` | `id` / `owner_id` / `name` / `model` / `system_prompt` / `endpoint_slug` / `credential_hash` / `ip_allowlist_json` / `budget_usd` / `budget_period` / `gateway_key_ref` / `status` / `created_at` / `updated_at` |
| `tool_calls` | `id`（即 `tool_call_id`）/ `run_id` / `round` / `tool_use_id` / `name` / `input_ref` / `state` / `result_ref` / `result_bytes` / `error_code` / `created_at` / `settled_at` / `recovered_at` |
| `session_events` | `id` / `run_id` / `seq` / `event` / `payload_json` / `created_at` |
| `idempotency_records` | `id` / `owner_id` / `method` / `route` / `key` / `payload_hash` / `status_code` / `response_json` / `created_at` / `expires_at` |
| `audit_records` | `id` / `actor_id` / `owner_id` / `agent_id` / `run_id` / `round` / `tool_call_id` / `action` / `request_id` / `ip` / `bytes` / `truncated` / `duration_ms` / `outcome` / `error_code` / `created_at` |

引擎五张表的列**以引擎形状为准**（`docs/design/2026-11-27-context-and-fold-shape.md`），
本文只列被索引/被平台读的那几列，**不重新定义**。

状态取值：`users` = active/disabled；`agents` = active/disabled；
`tool_calls` = pending/completed/expired/failed/aborted_after_dispatch；
`idempotency_records` = in_progress/completed/failed。
`runs` / `rounds` **没有 status**——收口看 `termination_reason` / `closed_at`。

### `store` 实现要求

引擎强制 `appendRound` + `load`；本平台承诺崩溃中途恢复，所以必须额外实现
`saveRunState` / `loadRunState` / `markRunState`，以及 `appendFold` / `loadFolds`
（缺折叠通道引擎会记 `store_folds_channel_absent` 降级，长会话压不下去）。
开启 `partialPersistence` 时另需 `appendRecoveryRow` / `listRecoveryRows`。

**历史不由平台组装**：引擎按 `run_id` 从这五张表读、按确定性算法渲染。
平台**不再传 `initialMessages`**（过渡期见 `DESIGN.md` §9）。

### 唯一约束与索引

- `users(email)` 唯一。
- `agents(owner_id, status)`；`agents(endpoint_slug)` 唯一；`agents(credential_hash)` 唯一。
- `runs(agent_id, created_at)`；`runs(parked_reason)`；`runs(heartbeat_at)`（reaper 判死扫描）。
- `rounds(run_id, round_no)` 唯一；`rounds(closed_at)`。
- `messages(run_id, round_no, msg_seq)` 唯一。
- `folds(run_id, seq)` 唯一。
- `notes(run_id, key)` 唯一；`notes(run_id, state, updated_at)`。
- `tool_calls(run_id, round, tool_use_id)` 唯一；`tool_calls(run_id, state)`。
- `session_events(run_id, seq)` 唯一（`seq` 即 SSE 游标）。
- `idempotency_records(owner_id, method, route, key)` 唯一；`idempotency_records(expires_at)`。
- `audit_records(owner_id, created_at)`；`audit_records(run_id, created_at)`；`audit_records(request_id)`。

所有主键与外键都是 `VARCHAR(32)`（引擎的 `run_id` / 消息序号按引擎形状）。

**与模型网关的库关系**：同实例、**不同 database、不同角色**。本节的表全部属于平台库；
网关的 key、花费、团队表不属于本平台，不得在平台迁移里引用、外连或 JOIN。
需要额度/花费时读网关的管理 API。详见 `DESIGN.md` §7。


### ID 前缀登记

| 实体 | 前缀 | 实体 | 前缀 |
|---|---|---|---|
| users | `usr` | agents | `agt` |
| runs（会话） | `run` | tool_calls | `tcl` |
| session_events | `evt` | idempotency_records | `idem` |
| audit_records | `aud` | | |

引擎的 `rounds` / `messages` / `folds` / `notes` 不自带 ID（用自然键），不需要前缀。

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

每条审计包含：谁发起（`actor_id`）、以谁的身份（`owner_id`）、哪个场景/会话/这一次回答/工具
（`agent_id` / `run_id` / `round` / `tool_call_id`）、动作、请求/结果字节数、
是否截断、耗时、结局、错误码、`request_id`、来源 IP、`created_at`。
敏感正文只存受控引用或 hash。

### 已知边界

- **两档凭证的泄漏后果不同**：场景凭证泄漏 = 该 agent 下**所有** session 可读写，需
  `rotate-credential` 立即止血；会话票据泄漏只影响**一个** session，且几分钟后自动失效。
  这也是为什么工具结果回传用短票据。
- 平台不执行调用方代码，因此不存在平台侧代码注入面；风险集中在工具参数与返回内容的
  大小、形状与传输失败分类上。
