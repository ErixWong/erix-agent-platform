# 契约范围

本文规定 HTTP、SSE、session 状态、连接器、
工具授权、存储、安全和配额语义。
所有接口均由平台实现；不是现存 API 的描述。

## 5. 对外 API

### 端点

| 方法 | 路径 | 用途 |
|---|---|---|
| POST | `/v1/keys` | 登录态创建 API key，仅回显一次 |
| DELETE | `/v1/keys/{key_id}` | 撤销 key 并终止其 session |
| POST | `/v1/agents` | 创建或发布 agent 定义 |
| GET | `/v1/agents` | 列出当前调用者可用 agent |
| POST | `/v1/sessions` | 以 agent 创建 session 和首个 run |
| POST | `/v1/sessions/{id}/messages` | 向 session 追加一条 user turn |
| GET | `/v1/sessions/{id}` | 读取 session、run 与终局摘要 |
| GET | `/v1/sessions/{id}/events` | SSE 事件流，支持事件游标续读 |
| POST | `/v1/sessions/{id}/resume` | 恢复可恢复的当前 run |
| POST | `/v1/sessions/{id}/abort` | 中止当前 session run |
| POST | `/v1/sessions/{id}/approvals/{aid}` | 批准或拒绝待审工具调用 |
| GET/POST | `/v1/mcp` | 外部 MCP client 的 Streamable HTTP 入口 |
| GET | `/v1/connectors/ws` | 连接器 WebSocket upgrade |
| POST | `/v1/connectors/claim` | long-poll 领活，返回一个 claim |
| POST | `/v1/connectors/complete` | long-poll 交回结果 |
| POST | `/v1/connectors/frames` | long-poll 传递其他协议帧 |

`/keys`、`/agents` 管理操作用平台登录 cookie
和 CSRF 防护；Agent API 用 Bearer API key。
连接器凭证独立绑定一个 connector，不接受用户
API key。不得把任何长效密钥放进 URL。

### 载具（已裁决）

消费者面一律 HTTP + SSE，平台不为消费者开 WebSocket。
上行动作（起 session、追加消息、中止、审批）都是普通
POST；下行事件是一条响应体不结束的 GET，靠 chunked
传输逐帧下发。依据：消费方可能是握不住长 socket 的
serverless，且 SSE 自带重连与 `Last-Event-ID` 续读。
WebSocket 只出现在 §7 的连接器面——那一面需要服务端
反向派发且用户环境不能入站，条件不同，结论才不同。

首消费者侧的对应形状：浏览器用自己的 cookie 连自己的
后端（同源 `EventSource` 可用，不需自定义 header），
消费者后端再做一条逐帧转发的流式代理。该代理不得把
上游响应整块缓冲后才吐，且必须把浏览器取消信号传到
上游。消费者后端也不因此变成连接器：它不执行工具。

身份代演（**待裁决，挡 §5 定稿**）：消费者后端持平台
API key 时，平台仍需知道「这次是替哪个用户执行」，
否则审计里「以谁的身份」一格失真、admin 门控无从判定。
两个候选未选：签名头加显式授予代演能力；或按 session
换发短期绑定用户的票据。后者隔离更干净，代价是多一次
往返与一张票据表。

API key 仅授权其登记的 owner，session 的所有权
不能由请求体覆盖。路由 scope 至少包括：
`agent:read`、`agent:write`、`session:create`、
`session:read`、`message:write`、`session:resume`、
`session:abort`、`approval:write`。
每个端点另校 session owner 和资源状态。

创建 session 的请求体含 `agent_id` 与首条 `text`；
202 响应含 `session_id`、`run_id`、`state` 和
首个事件游标。追加消息请求体含 `text`；
202 返回稳定 `message_id`、新 `run_id` 和 state。
resume/abort 返回当前 `run_id` 与迁移后 state。
approval 请求体为 decision 和可选 reason。

MCP 的 `tools/list` 只公开有权访问的 agent 代理；
`tools/call` 的 start/message 动作必须携带
`idempotency_key`。status/abort 映射同一 Agent API；
MCP adapter 不另建 session、队列或工具账本。
列表只给一个 `agent` 代理工具，参数含
`action=start|message|status|abort`；写动作含
`idempotency_key`。调用返回 session/run 标识，
长任务由 status 或 Agent API 事件流查询。

### 幂等键

所有 POST 写操作必须带 `Idempotency-Key`。
作用域为 owner、HTTP 方法、路由模板和 key。
平台持久化 payload hash、状态码和响应体。
同 key、同 payload 重放原响应；同 key 异 payload
回 `409 idempotency_conflict`。

创建 session 的重放返回原 `session_id` 与
`run_id`，不能再排一次任务。追加消息的 key
同时成为稳定 `messageId`；消息入库、幂等记录、
run 入队同一事务提交。

### 错误信封

所有非 2xx 响应均用同一信封；details 不含密钥、
原始凭证或未授权的工具参数。

```json
{
  "error": {
    "code": "scope_denied",
    "message": "Required scope is missing",
    "retryable": false,
    "request_id": "req_...",
    "details": {}
  }
}
```

使用稳定 code：`invalid_request`、`unauthorized`、
`scope_denied`、`not_found`、`conflict`、
`idempotency_conflict`、`lease_expired`、
`quota_exceeded`、`rate_limited`、`internal_error`。
传输失败不得返回成功形状的空结果；既有
mcp-dispatch 也把 TransportError 显式交给调用方
（`fde-workshop/apps/mcp-dispatch/src/httpClient.js:10-17`）。

### SSE

`GET /events` 返回 `text/event-stream`。
每事件有单调递增的 session `seq`；
`id` 使用事件 ID，重连以 `Last-Event-ID`
或 `?after=` 续读。服务端先写事件账本再发送。
游标过期时发送 `stream.reset` 和当前快照引用。

转发与续读判据（消费者面是流式的全部难度所在）：

- 每一帧写完立即 flush；上游用「拿到响应头即返回」的
  读取方式，不得整块缓冲。
- 平台周期发送注释行作心跳；周期由现测的最短空闲
  超时推导，不写常数。
- 事件先落 `session_events` 再发；断线重连按 `seq`
  续读，不依赖任何一条 socket 活着。
- 浏览器关闭后的命必须显式选定：要么传播 abort，
  要么留着供续读。默认泄漏就是白烧额度。
- 验收断言：首条 `text.delta` 的时间戳明显早于 run
  终局；拔客户端再按 `Last-Event-ID` 重连，缺失帧
  必须全补且 seq 无空洞。

| 外部事件 | 来源与投影 |
|---|---|
| `session.accepted` | API 入队完成 |
| `run.started` | worker claim 成功 |
| `text.delta` | `onDelta` 的文本片段 |
| `round.started` | `onEvent: round_start` |
| `round.completed` | `onRound` / `round_end` |
| `tool.call` | `onToolCall` 与 `tool_use` |
| `tool.progress` | 连接器 progress |
| `tool.result` | 连接器 result 经账本提交 |
| `usage` | `onUsage`，按 run 累计 |
| `approval.required` | 策略转入 waiting_approval |
| `run.state` | 平台状态迁移 |
| `run.completed` | 引擎正常终局 |
| `run.failed` | 引擎或平台失败终局 |
| `run.aborted` | 用户撤销或 key 撤销 |

事件名是平台稳定契约，不直接透传全部引擎
事件。`onDelta`、`onToolCall`、`onRound`、
`onUsage`、`onEvent` 是引擎观察入口
（`erix-llm-kit/README_cn.md:7-14,546-560`）。
tool.call 参数只返回调用者有权看到的脱敏投影。
HTTP 建流后的错误用 `stream.error` 后关闭；
客户端可 GET session 取得终局。

## 6. Session 状态机

状态是 session 当前 run 的投影；新 user turn
可在已结束 session 上启动下一个 run。
每次迁移先提交数据库与事件账本，再发 SSE。

### queued

- 进入：建 session、新 user turn 或显式 resume
  事务提交后。
- 退出：worker claim 后到 running；abort 到
  aborted；不可恢复输入错误到 failed。
- 触发者：Agent API、队列 worker、撤销处理器。
- 掉线：客户端断流不影响队列；worker 丢失由
  worker lease 回收后重新 claim。

### running

- 进入：worker 持有 run lease 并启动 erix。
- 退出：工具待执行到 waiting_tool；策略拦截到
  waiting_approval；可恢复故障到 paused；
  正常终局到 completed；异常到 failed；
  abort 到 aborted。
- 触发者：worker；abort 仅 API 或 key 撤销可触发。
- 掉线：SSE 断开不取消 run；worker 进程失联由
  reaper 对同一 run_id resume。

### waiting_tool

- 进入：引擎发出经服务端授权的工具调用，
  tool_calls pending 行提交后。
- 退出：result 对账成功回 running；等待审批改
  waiting_approval；租约过期且结果未知改 paused；
  调用失败改 failed；abort 改 aborted。
- 触发者：平台执行器、连接器交回、租约调度器。
- 掉线：重连先对账原 call_id；不能从 socket
    断开推断工具没执行。

### waiting_approval

- 进入：agent/工具策略要求人工确认，写入 approval。
- 退出：有权 reviewer 批准后回 running；
  拒绝到 failed；撤销到 aborted；策略等待超限
  转 paused。
- 触发者：平台策略、带 `approval:write` 的 reviewer。
- 掉线：审批状态持久化；连接器断线不自动批准。

### paused

- 进入：超预算、可恢复故障或未知工具副作用。
- 退出：修复原因且有权主体 resume 后到 queued；
  abort 到 aborted。
- 触发者：平台策略、owner 的 API、平台运维。
- 掉线：保持 paused；不持有 worker 或工具租约。

### completed

- 进入：引擎成功终局及 transcript/usage 提交。
- 退出：追加新 user turn 后到 queued。
- 触发者：worker 终局提交；owner 可创建新 turn。
- 掉线：终局与事件已落盘；GET 可重取。

### failed

- 进入：不可恢复模型、工具、持久化或协议错误。
- 退出：新 user turn 建新 run 到 queued；可恢复
  故障只有明确分类后才允许 resume。
- 触发者：worker、连接器失败对账、平台策略。
- 掉线：错误信封、run 终局和审计留存；
  不因客户端断线自动重试。

### aborted

- 进入：有权调用者 abort，或 key 撤销传播。
- 退出：本 run 终态；新 user turn 建新 run 到 queued。
- 触发者：session owner、key 撤销服务。
- 掉线：取消信号、fence 与终局先落库；
  晚到的连接器结果因 epoch 过期而拒收。

## 7. 连接器协议

WebSocket 和 long-poll 共用相同帧、调用 ID、
状态、fencing 与错误语义；WS 只降低延迟，
不是可靠性存储。业务动作仅有 claim 与 complete；
progress、心跳、续租是交付维护帧。

### 帧表

| 帧 | 方向 | 用途 |
|---|---|---|
| `hello` | C→S | 认证后声明 connector_id 与协议能力 |
| `grant` | S→C | 接受身份、授权范围和 manifest 对账结果 |
| `toolManifest` | C→S | 完整工具定义、schema、版本和 hash |
| `claim` | 双向 | 请求待办；响应含一个稳定 call_id |
| `progress` | C→S | 执行开始、进度或可诊断阶段 |
| `result` | 双向 | 交回结果；grant 可确认账本已提交 |
| `ping` | 双向 | 活性心跳，包含连接序号 |
| `renewLease` | C→S | 延长当前 lease；响应为 grant |
| `page` | 双向 | 大结果的取页、回页与确认 |

long-poll 用 `POST /claim` 取 claim、
`POST /complete` 交 result；其他帧走
`POST /frames`，帧体沿用同一 schema。
claim 的 wait 到期表示暂无工作，不代表失败。
所有帧含 `frame_id`、`protocol_version` 和
`connection_id`；认证只在握手 header/连接器凭证。
工具派发帧另含稳定 `call_id`、`lease_epoch`。

- hello 含 connector_id、manifest_version。
- toolManifest 含完整 tool_id、描述、inputSchema、
  读写级别、manifest_version 和 hash。
- claim 请求含 `mode=new|reconcile`；响应含一个
  call_id、tool_id、input、lease_until、epoch。
- progress 含 call_id、epoch、递增 progress_seq、
  阶段码和可选非敏感摘要。
- result 含 call_id、epoch、success/error、
  字节数、字符数和结果摘要。
- renewLease 含 call_id、epoch；过期或失权回拒绝。
- ping 含 nonce 与最近已确认 frame_id。
- page 含 result_id、cursor、seq、content、
  next_cursor 和 `phase=get|chunk|ack`。
- grant 确认握手、授权、manifest 版本或结果入账；
  否则携带稳定错误码。

### Lease 与心跳

上线前逐跳测反代、LB、NAT 和代理的最短
空闲超时 `T_idle_min`。心跳间隔 `H` 必须显著
小于 `T_idle_min`，且小于 lease TTL `L`；
按实测余量配置，不抄固定心跳常数。
断连日志必须打印 `connection_id`、上一帧时间、
断开时间及距上一帧间隔。

普通 lease TTL 应覆盖多个心跳间隔，且在
经 erix MCP HTTP 的单次请求上限 300s 以内；
该上限来自现有 HTTP 超时，不是 WS 存活时间
（`erix-llm-kit/bin/mcp.js:11`；
`erix-llm-kit/docs/mcp-design.md:55-59`）。
配置满足 `H << L < 300s` 时只适用于这条
MCP HTTP 路径；其他路径取部署实测的更小调用
上限。长任务必须拆成异步作业或显式续租，
不能假设单次 HTTP 请求可无限延长。

erix CLI 的 stdio 请求现为 120s、HTTP 请求
现为 300s，结果上限硬编码为 4096 字符（常量
`RESULT_LIMIT`，不是可配默认值）；这些是 CLI
MCP 载具约束，不用作 WS TTL
（`erix-llm-kit/bin/mcp.js:10-12`）。

续租在 lease 到期前提交；每次 claim/renew
递增 `lease_epoch` 并返回 fencing token。
complete/result 仅接受当前 connector、call_id、
epoch 和未过期 lease。过期结果默认拒绝。
连接器的用户侧执行记录按稳定 tool_id 去重；
无法证明副作用结果时报告未知并暂停，禁止
静默重做。

每个逻辑 `tools/call` 仅一行，以
`(run_id,engine_tool_id)` 唯一。状态为
`pending → issued(lease_until) → completed |
expired | failed`。到期先记 expired；只有重连
对账证明未执行、且同一 tool_id 可幂等重试时，
才在事务内回到 pending 并提升 lease_epoch。
否则 run 保持 paused。每次租约变化写审计记录，
不为重试复制逻辑 call 行。

### 重连对账与 manifest

每次 WS 或 long-poll 重连都必须发送完整
`toolManifest`，不以 hash 未变跳过；平台校验
schema，记录版本与差异，并用 grant 回报生效版。
manifest 中移除的工具不再新 claim；已发 lease
仍按原快照校验至终结。

对账顺序固定：hello → grant → toolManifest →
grant → `claim(mode=reconcile)` → 对账完毕 →
普通 claim。重连响应必须列出该 connector 名下
未终结 call_id、lease_epoch、最后进度和服务端
账本状态；连接器返回本地执行/结果摘要。结果
已落账则返回已完成；尚未执行可重新 claim；
本地状态不明则暂停，不冒充空队列。

### 大结果分页

最多 4096 字符的结果可 inline；大于 4096
字符时 result 先提交 `result_id`、字符数、
UTF-8 字节数、SHA-256、首个 cursor，不截断
为成功的完整结果。4096 这个值就是 erix CLI 里的
硬编码常量 `RESULT_LIMIT`（非可配默认值，见
`erix-llm-kit/bin/mcp.js:12`；
`erix-llm-kit/docs/mcp-design.md:59`）。

接收端用 page 请求 opaque cursor；连接器按
Unicode 字符边界回页，每页不超过 4096 字符，
携带序号、下一 cursor 和总内容 hash。连接器须
将 spool 持久化到收到最终 page 确认；平台收齐、
校 hash 后一次性提交 tool_calls 结果并确认。
未收齐时不得把片段当工具终局交给模型。
long-poll page 与 WS page 语义相同。

## 8. 工具授权模型

模型可见的有效工具集合严格等于：

`agent_allowlist ∩ MCP_tools_list ∩ session_grant`

用户原生 connector 若非 MCP，manifest 作为
`MCP_tools_list` 的等价能力快照。平台在服务端
执行交集、参数 schema 校验和会话 grant 校验；
未授权工具不得送入 erix 的 tools 定义，也不得
依赖模型自行守约。erix 工具和安全策略由宿主
提供（`erix-llm-kit/README_cn.md:24`；
`erix-llm-kit/README_cn.md:63-74`）。

连接器执行前必须再校：

- 规范化后的路径必须位于配置的路径 allowlist。
- 读、写、删除分别授权；缺省只读。
- shell / 任意命令缺省关闭，必须显式启用。
- 重新校验参数类型、长度、路径与 manifest 版本。
- connector_id、lease_epoch、tool_id 必须匹配。

方向不能反：文件和 shell 的真实权限在用户
环境。用户应把平台视为不可信调用方；平台服务端
裁剪不能取代连接器本机最终授权。若把策略只放
平台，恶意或缺陷平台仍可请求任意本地能力。

## 9. 数据模型

所有实体以单一字符串主键存储，DDL 为
`VARCHAR(32)`；禁止自增主键加业务串。
时间字段由应用写 UTC，DDL 不写
`DEFAULT CURRENT_TIMESTAMP`。
ID 用 `newId(prefix)`，即前缀加 `newID(16)`；
总长约 20 字符；随机段用 31 字符集
`23456789abcdefghjkmnpqrstuvwxyz`。
时间戳以该字符集作进制转换编码，禁止字符替换式
混淆；生成器按随机段长度分桶。字典序必须等于
严格生成序，时钟回拨沿用上次时间戳
（`AGENT-RULES.md:71-77`）。

### 表与索引

| 表 | 关键字段及状态 |
|---|---|
| users | id、email、status、created_at |
| api_keys | id、owner_id、hash、scopes、status、revoked_at |
| agents | id、owner_id、current_version_id、status |
| agent_versions | id、agent_id、model_slot、system_prompt、tool_allowlist、budget_json |
| connectors | id、owner_id、credential_hash、status、last_seen_at |
| tool_manifests | id、connector_id、version、hash、tools_json、status |
| sessions | id、owner_id、key_id、agent_version_id、grant_json、state、run_id |
| runs | id、session_id、seq、state、token_count、lease_epoch |
| session_messages | id、session_id、run_id、seq、role、body_ref |
| transcript_entries | id、session_id、run_id、seq、payload_json |
| tool_calls | id、run、tool id、connector、state、lease、args、result |
| tool_call_pages | id、call_id、page_no、cursor、sha256、blob_ref |
| session_events | id、session_id、run_id、seq、event、payload_json |
| approvals | id、session_id、call_id、reviewer_id、state |
| idempotency_records | id、owner_id、route、key、payload_hash、response |
| audit_records | id、actor_id、as_user_id、action、bytes、duration_ms |

状态列取值：users 为 active/disabled；api_keys 为
active/revoked/expired；agents 为 draft/active/disabled；
agent_versions 为 draft/published/retired；connectors 为
active/offline/revoked；tool_manifests 为 active/retired。
sessions 与 runs 使用 §6 的状态；approvals 为
pending/approved/rejected/expired；幂等记录为
in_progress/completed/failed。调用账本的状态和重派
约束见 §7。

主键以外的唯一约束和索引：

- `api_keys(hash)` 唯一；按 owner、status 查询。
- `agents(owner_id,status)`；版本按 agent_id、id 查。
- `tool_manifests(connector_id,version)` 唯一。
- `connectors(owner_id,status)`；按 last_seen_at 清理。
- `sessions(owner_id,created_at,id)` 与
  `(owner_id,state,created_at)`。
- `runs(session_id,seq)` 唯一；按 state、lease_until
  扫描 worker 租约。
- `session_messages(session_id,seq)` 唯一。
- `transcript_entries(session_id,seq)` 唯一；
  `(run_id,seq)` 读取引擎账本。
- `tool_calls` 另存 run_id、engine_tool_id、
  connector_id、lease_until、lease_epoch、args_ref、
  result_ref 和 error_code。
- `tool_calls(run_id,engine_tool_id)` 唯一；
  `(connector_id,state,lease_until)` 领活扫描。
- `tool_call_pages(call_id,page_no)` 唯一。
- `session_events(session_id,seq)` 唯一；
  用 seq 作 SSE 游标。
- `idempotency_records(owner_id,route,key)` 唯一。
- 审计按 owner_id、created_at 和 session_id 索引。

所有上述表的 id、外键均为 `VARCHAR(32)`。
event seq、run seq 是会话内/会话序号，不作主键。
insert/update 时间由应用层统一写入。

### ID 前缀登记

新增实体前在项目数据模型前缀表登记；
以下为本设计预留名，不表示已经落到某仓。

| 实体 | 前缀 | 实体 | 前缀 |
|---|---|---|---|
| users | `usr` | api_keys | `key` |
| agents | `agt` | agent_versions | `av` |
| connectors | `con` | tool_manifests | `tmf` |
| sessions | `ses` | runs | `run` |
| session_messages | `msg` | transcript_entries | `trn` |
| tool_calls | `tcl` | tool_call_pages | `tcp` |
| session_events | `evt` | approvals | `apr` |
| idempotency_records | `idem` | audit_records | `aud` |

实现还须通过规则要求的同毫秒至少 5000 个
严格递增、不同随机段长度分别递增、时钟回拨后
仍递增断言（`AGENT-RULES.md:75-81`）。

## 10. 安全与配额

### Key 生命周期

API key 只存服务端 HMAC-SHA-256 hash 和非秘密
key_id；明文 secret 创建时仅回显一次。校验使用
常量时间比较并支持服务端 pepper 轮换。

撤销流程必须可终止在飞 session：

1. 事务把 key 标为 revoked，写审计事件。
2. 查出 key_id 绑定的非终态 session，
   写 abort_requested 和递增 fence_epoch。
3. 发布 worker 唤醒信号；worker 在每轮、
   工具派发前检查 key 状态并触发 abort。
4. 连接器 renewLease / result 校验 session
   fence 与 key 状态；撤销后的旧 epoch 拒收。
5. 已开 SSE 收到 run.aborted 后关闭；失联 worker
   由 reaper 终结，不能凭重连恢复被撤销的 run。

撤销判据：测试在工具等待期间撤销 key，断言
session 进 aborted、连接器晚到 result 被拒绝、
之后 GET/消息写入均为 401 或 403。

### 三类预算

- Token：每 run 有 input、output、total 上限；
  用量累加自 erix usage 事件，超限停止生成。
- 次数：每 key 的 API 请求、每 session 的 run
  数、每 run 的工具调用数均有独立限额。
- 字节：API 请求体、连接器输入/输出、SSE 事件
  和累计结果存储分别计量，超限报 quota_exceeded。

预算耗尽转 paused 或 failed，由 agent 定义明确
策略；不得静默截断后报告完整成功。

### 审计字段

每条记录包含：谁发起（actor_id、api_key_id）；
以谁的身份执行（owner_id、session owner）；
操作、agent_id、session_id、run_id、tool_id、
connector_id；请求/结果字节数；是否截断；
耗时、结局、错误码、request_id、IP、
created_at。敏感正文仅存受控引用或 hash。

## 未验证

- 需业务负责人裁决平台落点：`fde-workshop`、
  `touwaka`、`erix-llm-kit`、新开仓或嵌入
  `ai-strategy-board`；逐项代价和判据见
  `DESIGN.md` §2。
- 需平台负责人裁决 §5 的**身份代演**方式（签名头加
  代演授权，或每 session 短期票据），未定前 §5 不定稿；
  并确认 owner/key 的签发责任。
- 需运维在真实反代、LB、NAT 路径测最短
  idle timeout、WS/SSE 缓冲和 long-poll 上限；
  本文未虚构这些值。
- 需业务和隐私负责人确定 transcript、审计、
  tool result 的保留期限及删除义务。
- 需 Windows 环境负责人确认 .NET connector
  的安装、服务账号、升级和防火墙策略。
- 需业务负责人先定义多租户价值与隔离验收；
  未满足前不启动多租户实现。
- 本机完整 WebSocket 覆盖面、策略审批角色、
  各类预算数值及数据库产品选择未在本轮证据
  中确认，不把它们写作既有事实。
