# 设计：agent-platform

> 定位的权威表述在仓库根 `README.md`，本文不复述，只写边界与机制。

> **用词**：`session` = **一次对话**，这是本文唯一的对外概念。调用方只知道 session。
> 平台每收到一条用户消息，就向引擎发起**一次 `runToolLoop` 调用**；这一次调用**不是实体**，
> 引擎只是往同一个 `run_id`（会话）里追加轮次。事件用 `turn.*` 表示"这一次调用结束了"。
> 引擎把一次模型往返叫 `round`，比一次调用更细。
> ⚠ 引擎（erix-agent）的 `session` **不是本文的 session**：它的 `session.id` 就是 `runId`，
> 而 `runId` = **一段会话**，跨所有消息不变。

## 1. 目标与非目标

**目标**：业务系统以「一次建场景 + 一条 SSE + 若干 POST」接入，获得一个可多轮对话、
可调用自己工具的 chatbot。接入成本是本产品的 KPI，但**不用行数当判据**（见 §8）。

**非目标**：见 `README.md`「明确不做」。特别地，平台**不执行**任何用户代码、shell 或文件操作，
也不提供审批原语。

## 2. 落点与委托边界

**落点：本仓 `agent-platform`。** 理由不是"新开仓更干净"，而是下面四条与既有宿主平台不同：

| 维度 | 既有宿主平台 | 本平台 |
|---|---|---|
| 信任模型 | 容器里跑任意代码，容器是信任边界 | 平台内不跑任意代码，只需租户隔离 |
| 消费者 | 人 + 浏览器 | 系统 + API |
| 生命周期 | 长命工位（人上班就在） | 一次执行只几十秒；session 长命，但只占数据库行 |
| 计费口径 | 每人花多少 | 每场景 / 每调用方花多少 |

把本平台塞进「容器是信任边界」的宿主，会把容器生命周期、镜像、卷一并引进来，
换回一个本平台不需要的隔离。**不搬。**

**委托给模型网关**：模型路由、模型白名单、额度、限流、花费统计、上下文窗口元数据（具体产品见 `README.md` 角色对照）。
**本平台不实现第二套**。平台侧只保存：

- `agents.model`（网关里的模型名）
- 额度与周期两个字段的**真相**，重铸网关 key 时从库恢复
- 每个 agent 一把网关 virtual key 的引用

原则照抄成熟做法：**库是真相，网关 key 是可抛弃的载体。**

**两把 key 不许混**：

| 谁 → 谁 | 凭证 | 决定什么 |
|---|---|---|
| 调用方 → 平台 | `agents.credential_hash` | 谁能进来用这个场景 |
| 平台 → 模型网关 | 每 agent 一把 virtual key | 花谁的钱、能用哪些模型 |

混成一把的后果：调用方凭证泄漏 = 有人能花你的预算。

## 3. 分层与职责

- **控制面**（平台）：账号、场景（agent）定义、凭证、session 与执行元数据、审计。
- **数据面**（平台）：场景面 API、SSE、执行调度、事件账本、transcript 持久化。
- **治理面**（平台）：服务端工具面裁剪、字节配额、审计、凭证撤销传播。
- **模型面**（委托）：模型网关负责模型、额度、限流、花费。
- **执行面**（调用方）：调用方后端执行自己的工具；平台不接触它的内网、文件、凭据。

引擎是库：`runToolLoop` 一个函数，宿主注入 `executeTool`、`store`、`provider`、`modelConfig`。
队列、调度、重试、reaper、超时、安全策略**全部归本平台**——这是引擎明文推给宿主的边界。

## 4. 会话、轮与执行

**三层，全部来自引擎，平台不另造：**

| 层 | 一行是什么 | 谁定义 |
|---|---|---|
| **会话** | 引擎的 `runs` 一行，`run_id` 跨所有消息不变 | 引擎 |
| **轮（`round`）** | **一次模型往返**（`rounds` 一行，`round_no` 从 0 起） | 引擎 |
| **消息** | `messages` 一行，挂在轮下，按 `msg_seq` 排 | 引擎 |

**「一次回答」不是实体。** 一条用户消息到最终文本，通常是**多个轮**：

```
round 0: 模型返回 text + tool_use      ← provider_stop_reason = tool_use
round 1: 工具结果喂回去 → 最终文本       ← provider_stop_reason = end_turn
```

引擎明确说「一次 `runToolLoop` 调用不是实体」，所以平台不为它建表。平台只在 `runs` 行上留一个
**当前调用槽位**（`tools_snapshot_json`、`attempt`），覆盖写——resume 只关心当前这次。

**三条固定规则**：

1. `system_prompt` 属于 agent，**改了就立刻生效**（含存量会话，不冻结、不拍快照）。
   审计要能回答"当时用的是哪版"，靠 `runs.agent_prompt_hash` 留痕，不靠快照。
2. `tools` 属于**这一次调用**，由调用方每次发消息时给，覆盖写进 `runs.tools_snapshot_json`。
   不冻结、不做版本、不做 hash 校验。**resume 也用新工具**（请求体带 `tools`）；
   只有 reaper 自动恢复（没有调用方在场）才用最后一次快照。
3. **新消息 = 追加轮次，不是新建会话**；若上一次调用还没结束，先隐式 abort 它（见 §6）。

**历史不由平台组装。** 引擎按 `run_id` 从五张表读，按确定性算法渲染上下文。
平台**不传 `initialMessages`**——那是过渡期的旧路径（见 §9 的过渡说明）。

**`store` 的必需面**：引擎强制 `appendRound` + `load`；平台必须额外实现
`saveRunState` / `loadRunState` / `markRunState`（否则崩溃回不到崩溃点）与
`appendFold` / `loadFolds`（否则折叠通道缺失、长会话压不下去）。

**模型元数据必须喂给引擎（漏了不报错，只会静默不压缩）。** 引擎推导折叠预算需要
`contextWindowTokens` 与 `maxOutputTokens` **两个同时可得**；缺一个就推不出预算，
只能发出 `model_metadata_missing` 并把本次的压缩与输出预算**禁用**。
失败模式是静默的——跑到上下文超限才发现。

**保留期**：引擎的五张表按审计要求长期保留（企业审计 10 年）；
`session_events` 里的事实事件（`tool.call` / `turn.*` / 状态迁移）同样长期保留，
但流式碎片（`text.delta` / `reasoning.delta`）**只保留 24 小时**，够断线续读即可。


## 5. 工具回路

一次工具往返（完整时序见 `DATAFLOW.md` 图 2）：

1. 引擎发出工具调用 → 平台校验工具面 → 写 `tool_calls` 一行（`pending`）
2. 平台把 `tool.call`（含 `tool_call_id` / `name` / `input`）**推在调用方那条 SSE 上**
3. 平台侧 `executeTool` 挂起，等两件事之一：POST 到达，或超时
4. 调用方执行完 → `POST /v1/a/{agent_id}/sessions/{id}/tool-response/{tool_call_id}`
5. 平台按 `(run_id, round, tool_use_id)` 认账、按 `tool_call_id` 幂等入账 → resolve → 引擎继续 → 新事件继续推同一条 SSE

**四条规则**：

- **幂等键是 `(run_id, tool_call_id)`**。已 `completed` → 返回原结果、不重复触发；
  `pending` → 接受并触发；不存在 → 404；`termination_reason` 非空 → 409。**不需要 lease / epoch / fencing。**
- **`tool.call` 是指令，不是广播**：一个 session 同时只有**一条活动 SSE** 接收 `tool.call`；
  其余连接是只读观察者（只收 `text.delta` / `usage` 等，不收 `tool.call`）。
  不写这条，两个浏览器 tab 就是两次副作用。
- **等待上限必须平台给**（引擎不管）：默认 30s，工具 schema 可声明 `timeoutMs` 覆盖，
  平台取 `min(声明值, 硬上限)`。**不让模型在调用时填超时。** 到点 → `tool_call` 记 `expired`
  → `runs.parked_reason = tool_timeout`（不是七态状态机），推 `tool.call.expired`。
- **崩溃恢复不猜状态**：引擎的形状是「未结清的工具调用恢复时**不自动重跑**，只补一条
  `is_error: true` 的"状态未知"桩，判断交给模型」。模型收到的是正文，不是结构化字段
  （`erix.executionStatus` 是 `onWire: false` 的引擎内部事实，模型看不到）。
  ⚠ **0.34.0 仍是旧行为**（`replayPolicy` + 工具声明 `replay: safe|unsafe`，配置位置
  `config.run.*`）。这条以引擎目标态为准；平台**不实现第二套策略**，落地时跟随引擎。

## 6. 并发与生命周期

**同进程 async，不起子进程、不起容器。** `runToolLoop` 就是一次 `await`：等网络时让出事件循环，
45 个并发调用的 CPU 占用接近 0。

**并发上限 = 平台并发配额**，与会话数无关。

**新消息 = 往同一个会话追加轮次**（`run_id` 不变）。若上一次调用还没结束，先隐式 `abort` 它，
再追加新消息。不排队、不拒绝（排队会让用户干等一个可能永不返回的工具）。

**abort 时若有已派发的工具调用** → `tool_calls` 记 `aborted_after_dispatch` 并写审计：
外部副作用**可能已发生**，结果被丢弃。迟到的 POST → 409。不写这条，打断一次就账实不符。

**新的调用必须等旧的完全不再写 `store` 之后才启动**，否则两次调用会并发写同一本账。

**停着等外部条件的（`parked_reason` 非空）不自动恢复**，不占内存、不占 worker，只占数据库行。
由 `POST .../resume` 或调用方放弃后自然留在历史里。

**平台不维护七态状态机**：`queued` / `running` / `waiting_tool` 是内存态，进程没了就没有意义；
落库的只有 `termination_reason`（引擎）+ `parked_reason`（平台一列）。见 `CONTRACT.md` §2。

**真正会卡住全站的不是 await，是同步代码**：大 transcript 的 `JSON.parse/stringify`、
token 估算、大字符串拼接。判据是「单次事件循环 tick 的同步工作量」，不是「有多少个 await」。


## 7. 部署形态

- **单实例 Node 进程起步**（副本数 1），一个进程并发承载多个执行。
  单实例的代价是三条：进程崩溃时在飞执行全断（靠 reaper + resume 恢复，不丢数据）；
  不能滚动升级不中断；不能横向扩。扩容路径是「先补进程间通知，再上多副本」，不需要改协议。
- 前置反代负责 TLS、路由、限流、SSE 转发。**SSE 路径必须关闭响应缓冲、逐帧 flush**，
  读超时大于应用心跳间隔；心跳周期与空闲超时**由实测推导**，不写常数。
- 持久状态全在数据库，反代不要求粘性会话（热路径 await 在单实例下天然满足；上多副本时
  由进程间通知补齐）。
- 运行时 Node 版本必须满足引擎声明的最低版本。
- 部署 `healthz` 端点；容器化时数据目录、密钥、健康检查按全局容器规矩。
- **数据库拓扑：与模型网关共用同一个 Postgres 实例，但各自独立的 database 与角色。**
  平台库 `agent_platform`、网关库 `litellm`，角色 `platform_app`（运行时）/ `platform_migrate`
  （迁移）/ `litellm`（网关）互不重叠，跨库外键不可能也不需要。
  - **不共库、不共 schema**：网关的迁移与 ORM 只动它自己的库，平台升级与网关升级互不牵连。
  - **花费一律走网关管理 API**，不查它的表——它的内部 schema 会随版本变。
  - **连接池预算各自设上限**，避免一方打满饿死另一方。
  - **故障域不对称，要认**：平台库丢 = 额度真相丢了，而网关仍按旧 key 继续放行（需告警）；
    网关库丢 = 花费历史丢了，但额度真相还在平台库，可从库里重铸 key 恢复额度。
    因此平台库是**必须**备份的那一个。

## 8. MVP 门禁与押后

门禁是**可执行的测试**，不是文档里的断言。业务代码为 0 时，以下全部**未落地**。

- **场景与凭证**：`node --test test/api-agents.test.js` —— 有效凭证可建 session；
  无凭证 403；同幂等键同 payload 重放原响应，异 payload 409。
- **session 与 resume**：`node --test test/session-resume.test.js` ——
  fake provider 跑两轮；杀掉 worker 后原 `run_id` resume；同 `message_id` 只出现一次。
- **工具回路**：`node --test test/tool-roundtrip.test.js` —— `tool.call` 推到 SSE；
  POST 结果后引擎继续；同 `tool_call_id` 二次 POST 返回原结果且不重复触发；
  超时后 `runs.parked_reason = tool_timeout` 且推 `tool.call.expired`。
- **流式与续读**：`node --test test/stream-resume.test.js` —— 首条 `text.delta` 的时间戳
  明显早于本次回答终局（否则就是被整块缓冲了）；拔客户端后按 `Last-Event-ID` 重连，
  缺失帧全补且 `seq` 无空洞。
- **隐式打断**：`node --test test/implicit-abort.test.js` —— 工具等待期间发新消息，
  引擎 `termination_reason = aborted`、`tool_calls` 记 `aborted_after_dispatch`、迟到 POST 得 409。
- **重放策略**：`node --test test/replay-policy.test.js` —— 未声明 `replay` 的工具在
  resume 时**不被重跑**（断言引擎没有再次调用 `executeTool`），模型收到的是
  `is_error: true` 的 `tool_result` 正文。**不要断言 `executionStatus` 字段**：它 `onWire: false`，模型看不到。

**押后项（各挂事实判据，触发前不实现）**：

- **多租户隔离**：**v1 不支持**。v1 是**单 owner 私有部署**：`owner_id` 字段保留（方便以后加），
  但服务端不做跨 owner 隔离校验，也不对外宣称支持多组织。下一版再定。
- **平台作 MCP server**：判据是出现一个**别的 owner 的系统**要把本平台 agent 当工具调。
- **横向扩容**：判据是压测证明单实例达到已批准的容量/延迟阈值。届时的最小机制不是 lease/fencing
  协议，而是一条原子领取：`UPDATE runs SET worker_id = ? WHERE id = ? AND worker_id IS NULL`。
- **工具结果分页**：判据是出现真实的大结果需求；在此之前用字节配额拒绝，不做分页协议。

## 9. 失败与告警

### 重试分类（不是所有失败都该重试）

| 故障 | 重试 | 由谁 | 说明 |
|---|---|---|---|
| 模型 provider 超时 / 5xx | 是 | **引擎** | 引擎自带 `config.timing.retry`，平台不包第二层 |
| 工具等待超时 | **否** | — | 重试等于重复副作用。`parked_reason = tool_timeout`，等补交或放弃 |
| worker 崩溃（心跳丢失） | 是 | 平台 reaper | 用**同一 `runId`** resume |
| 数据库瞬时错误（死锁 / 连接断） | 是 | 平台 | 指数退避 + jitter |
| 契约错误（4xx、schema 不合法） | **否** | — | 直接 `failed`，重试只是浪费 |
| 额度耗尽 | 否 | — | `parked_reason = quota_exhausted`，等充值 |
| SSE 推送失败 | 否 | — | 靠 `Last-Event-ID` 重连补，服务端不重推 |

### reaper 重试算法

- `runs.attempt` 每次 resume 加一，上限 **3**；到顶 → `failed`，`error_code = retry_exhausted`，写审计。
- 退避 1s → 2s → 4s，加 ±20% jitter（避免多个执行同时被拉起撞在一起）。
- 重试期间对客户端不可见；只有落终局或 `parked_reason` 非空才推事件。
- **重试是安全的，前提是 resume 时 unsafe 工具不重跑**（引擎 `replayPolicy: per-tool-declaration`
  的保证）。这条前提不成立，整套重试策略就不成立。

### 告警（v1 单 owner 私有部署：一个 webhook + 一个邮箱，不建告警系统）

| 事件 | 阈值 | 为什么 |
|---|---|---|
| `turn.failed` 速率 | > N/分钟 | 模型或工具批量挂 |
| `parked_reason` 非空的会话堆积 | > N 个且 > 1 小时 | 调用方不回话，或额度耗尽 |
| reaper 连续回收 | > N 个/分钟 | worker 在反复崩，不是偶发 |
| `model_metadata_missing` | **出现即报** | 压缩被静默关闭，跑到超窗才发现 |
| 网关 `quota_exceeded` 连续 | > N 次 | 额度配置错了 |
| DB 连接池等待 | > X ms | 平台与网关共用实例，可能被对方拖死 |

告警正文必须带 `run_id`、`session_id`、`request_id`、`error_code`；否则收到也只能靠猜。

### 自动止血（告警动作）

告警可以配一个动作，触发即**禁用对应会话**（`runs.disabled_at` + `disabled_by = auto:<规则名>`），
语义见 `CONTRACT.md` §4「会话禁用」。适用的是这几条：

| 告警 | 动作 |
|---|---|
| 单会话工具调用速率异常（疑似被刷） | 禁用该会话 |
| 单会话 `quota_exceeded` 连续 N 次 | 禁用该会话 |
| 同一凭证短时间内出现大量 `401` / `idempotency_conflict`（疑似被撞库或凭证泄漏） | 禁用该凭证名下所有会话 |
| `turn.failed` 速率异常且集中在少数会话 | 禁用这些会话，保留其余 |

**不自动禁用**的：`model_metadata_missing`、DB 连接池等待——那是平台自身配置问题，禁会话治不了。

**自动禁用是止血，不是判决**：它只冻结会话、不删数据、不解凭证；解禁要人来做
（`POST .../enable`，只有 owner 或运维）。
