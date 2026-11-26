# 数据流

> 画法：**虚线 = 本设计新增、尚未落地；实线 = 盘上已存在**。每张图后面跟一张归属表——
> 画进图里却找不到归属的组件，是这类文档最贵的错误。

## 图 1 · 主数据流

```mermaid
flowchart TB
  subgraph CALLER["调用方（已存在，本仓之外）"]
    BR["浏览器前端<br/>自家登录态"]
    BE["业务后端<br/>持场景凭证 · 解析 SSE · 执行工具"]
    DB1[("业务自己的库")]
  end

  subgraph PLAT["本平台（未实现）"]
    ADM["管理面<br/>建场景 · 轮换凭证 · 看历史"]
    API["场景面 API<br/>/v1/a/{agent}/sessions…"]
    IDM[("idempotency_records<br/>owner+method+route+key 唯一")]
    SES[("sessions · runs · session_messages<br/>session_events · transcript_entries")]
    TCL[("tool_calls<br/>(run_id, engine_tool_id) 唯一")]
    AUD[("audit_records")]
    WRK["worker：领取 run 并执行"]
    ERX["引擎 runToolLoop<br/>tools 来自本次 run 的声明"]
    EXE["executeTool 端口<br/>推 tool.call 后挂起等待"]
    SSE["SSE 出口<br/>先写事件账本再发 · seq 游标"]
    RPR["reaper：心跳判死 + resume"]
  end

  subgraph GW["模型网关（已存在）"]
    LLM["模型网关<br/>模型 · 额度 · 限流 · 花费"]
  end

  BR -->|提问| BE
  BE -.读.-> DB1
  BE ==>|"POST /sessions · /messages"| API
  BE <==>|"GET /events（SSE 下行）"| SSE
  BE ==>|"POST /tool-response/{call_id}（上行）"| API
  ADM -.->|"建场景 · 凭证 · 额度"| API
  API --> IDM
  API ==>|"同事务：消息 + 幂等 + run 入队"| SES
  SES --> WRK
  WRK ==>|"每 run 注入 tools 快照"| ERX
  ERX ==>|工具调用| EXE
  EXE ==>|写 pending 行| TCL
  EXE ==>|推 tool.call| SSE
  EXE -.超时.->|记 expired → paused| SES
  TCL ==>|结果入账 · 引擎继续| ERX
  ERX ==>|"onDelta · onToolCall · onRound · onUsage"| SSE
  ERX <-->|模型调用| LLM
  LLM -.->|额度与花费| ADM
  RPR -.->|"心跳超时：同 run_id resume"| WRK
  API --> AUD
  EXE --> AUD

  classDef todo stroke-dasharray:5 5,stroke:#8a8a8a,color:#333;
  class ADM,API,IDM,SES,TCL,AUD,WRK,ERX,EXE,SSE,RPR todo;
```

## 图 2 · 一次工具调用的往返

```mermaid
sequenceDiagram
  autonumber
  participant E as 引擎 runToolLoop
  participant X as executeTool 端口
  participant L as tool_calls 账本
  participant S as SSE 出口
  participant B as 调用方后端
  E->>X: 工具调用（engine_tool_id, name, input）
  X->>L: 插 pending（唯一键 run_id + engine_tool_id）
  X->>S: 推 tool.call（含 tool_call_id 与 timeout_ms）
  S-->>B: SSE 帧
  Note over X: 挂起：Promise.race(结果, 超时)
  B->>B: 执行自己的工具（按 tool_call_id 去重）
  alt 正常返回
    B->>X: POST /tool-response/{tool_call_id} {ok, content}
    X->>L: pending → completed
    X->>E: resolve → 引擎继续下一轮
  else 等待超时
    X->>L: pending → expired
    X->>S: 推 tool.call.expired
    Note over E: run 进 paused，释放 worker
  else 引擎被 abort（新消息隐式打断）
    X->>L: 记 aborted_after_dispatch + 审计
    B->>X: 迟到的 POST
    X-->>B: 409 run_terminal
  end
```

## 图 1 节点归属

| 节点 | 状态 | 依据 |
|---|---|---|
| 调用方前端 / 后端 / 业务库 | 已存在 | 本仓之外 |
| 引擎 `runToolLoop`、`executeTool` 端口、`store` 端口 | 已存在（库） | 引擎的宿主契约 |
| 引擎的 silence 超时只作用于 provider 流、**不**作用于工具执行 | 已存在（契约） | 引擎契约「Tool execution is not silence」 |
| `replayPolicy` / `replay: safe\|unsafe` | 已存在（契约） | 引擎契约「Tool replay policy」 |
| 模型网关（模型 / 额度 / 限流 / 花费） | 已存在 | 具体产品见 `README.md` 角色对照 |
| 管理面、场景面 API、SSE 出口、worker、reaper | **未实现** | 本文与 `CONTRACT.md` |
| `tool_calls` 账本、幂等记录、审计 | **未实现** | `CONTRACT.md` §5 |
| 工具等待超时（30s 默认 + 工具声明 + 平台硬上限） | **未实现** | `CONTRACT.md` §3 |

## 图上故意没画的东西

- **没有连接器守护进程**：调用方后端本身就是执行器，它通过同一条 SSE 收 `tool.call`、
  用普通 POST 交结果。平台不主动连接调用方的内网。
- **没有 WebSocket**：消费者面只有 SSE 下行 + POST 上行。SSE 的 `id`/`Last-Event-ID`
  已经承担了断线续读，不需要自己维护 socket 级的心跳与 fencing。
- **没有 lease / epoch / fencing**：只有一个等待者，`(run_id, tool_call_id)` 幂等键足够定性。
- **没有审批状态**：审批属于工具提供方，不属于平台。
- 队列与 reaper 的实现细节：单实例起步，扩容时补进程间通知，不改协议。
- 反代与 LB 的空闲超时：值必须现测，本文不写常数。
