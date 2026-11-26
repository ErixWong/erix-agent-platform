# 数据流图（配套 DESIGN.md / CONTRACT.md）

> 画法沿用 `fde-workshop/docs/12-topology.md` 的口径：**虚线 = 本设计新增、
> 尚未落地；实线 = 盘上已存在**。每张图下面跟一张事实表，画进图但没有证据的组件
> 是这类文档最贵的错误。

## 图 1 · 主数据流

```mermaid
flowchart TB
  subgraph EXT["消费者（已存在）"]
    BR["浏览器：看板页面<br/>cookie 身份"]
    ASB["Asb.Api 后端（IIS in-process，没有 Node）<br/>服务端代理 SSE，key 不进浏览器"]
    SDB[("SQLite strategy.db")]
  end

  subgraph PROBE["验收工装（工具面，不是租户）"]
    PI["pi：MCP 边界探针<br/>同 owner 同 key 同信任域<br/>不计入租户"]
  end

  subgraph PLAT["托管平台（本设计，未实现）"]
    API["/v1/sessions · /v1/agents · /v1/mcp<br/>Bearer key + scope + owner 校验"]
    IDM[("idempotency_records<br/>owner+method+route+key 唯一")]
    SES[("sessions · runs · session_messages<br/>session_events")]
    TCC[("tool_calls 账本<br/>唯一键 (run_id, tool_id)<br/>pending→issued→终局")]
    PGC[("tool_call_pages<br/>cursor + sha256")]
    TRS[("transcript_entries · run snapshot<br/>由平台实现的 store")]
    WRK["worker：持有 run lease"]
    ERX["erix-agent runToolLoop<br/>tools 已被服务端裁成三方交集"]
    EXE["executeTool 端口<br/>平台内结构化函数，不是 MCP"]
    GTW["连接器网关<br/>WS upgrade 或 long-poll claim"]
    RPR["reaper：租约回收 + fencing"]
    SSE["SSE 出口<br/>先写事件账本再发，seq 游标"]
    APV["approvals<br/>waiting_approval 的落点"]
    KEY["key 撤销：revoked + fence_epoch 递增"]
  end

  subgraph USR["用户环境（在它眼里，平台才是不可信调用方）"]
    MFT["toolManifest<br/>每次重连全量重发，不按 hash 跳过"]
    CNR["connector：拨出守护进程<br/>不需要入站端口"]
    POL["本机最终授权：路径 allowlist<br/>读写分档 · 默认无 shell · 参数再校"]
    CAP["本地能力：文件系统读写 · 本地 MCP server"]
  end

  BR -->|提问| ASB
  ASB -.读.-> SDB
  ASB ==>|"POST /v1/sessions · 追加消息"| API
  ASB ==>|"GET /v1/sessions/:id/events"| SSE
  PI ==>|"探针：tools/list · tools/call<br/>验协议可用，不当租户算"| API
  API --> IDM
  API ==>|"同一事务：消息 + 幂等 + run 入队"| SES
  SES --> WRK
  WRK ==>|"appendUserTurn 后起 run<br/>崩溃后同 run_id resume"| ERX
  ERX <-->|"store 读写 · partialPersistence 需 stream"| TRS
  ERX ==>|"授权后的工具调用"| EXE
  EXE ==>|写 pending 行| TCC
  EXE -.策略命中.-> APV
  APV -.批准则回 running.-> ERX
  TCC --> GTW
  CNR ==>|"hello → grant → toolManifest → grant"| GTW
  GTW -->|manifest 对账结果与授权范围| MFT
  MFT --> CNR
  CNR ==>|"claim(mode=reconcile) 先对账再领新活"| GTW
  GTW ==>|"派发：call_id + input + lease_until + epoch"| CNR
  CNR --> POL --> CAP
  CNR ==>|"result 带 epoch"| GTW
  GTW ==>|"不大于 4096 字符：inline"| TCC
  GTW ==>|"大于 4096 字符：分页取页"| PGC
  PGC ==>|"收齐并校 hash 后一次性入账"| TCC
  TCC ==>|对账成功，回到下一轮| ERX
  ERX ==>|"onDelta · onToolCall · onRound · onUsage"| SSE
  RPR -.->|"租约过期：先恢复工具账本再 resume"| WRK
  KEY -.->|每轮与派发前校 key 状态| WRK
  KEY -.->|旧 epoch 的结果拒收| GTW

  classDef todo stroke-dasharray:5 5,stroke:#8a8a8a,color:#333;
  class API,IDM,SES,TCC,PGC,TRS,WRK,ERX,EXE,GTW,RPR,SSE,APV,KEY todo;
```

## 图 2 · 一次工具调用的往返（含断线与 fencing）

```mermaid
sequenceDiagram
  autonumber
  participant E as erix runToolLoop
  participant X as executeTool 端口
  participant L as tool_calls 账本
  participant G as 连接器网关
  participant C as connector
  participant U as 用户环境
  E->>X: 授权后的工具调用（engine_tool_id）
  X->>L: 插 pending（唯一键 run_id + engine_tool_id）
  C->>G: claim(mode=new)
  G->>L: pending→issued，递增 lease_epoch，给 fencing token
  G-->>C: call_id + input + lease_until + epoch
  C->>U: 先过本机最终授权，再执行
  U-->>C: 结果
  Note over C,G: 断线、发版、合盖是常态 —— socket 不是可靠性存储
  C->>G: 重连：hello → toolManifest → claim(mode=reconcile)
  G-->>C: 我名下未终结的 call_id 与服务端账本状态
  C-->>G: result（带 epoch）
  alt epoch 仍有效
    G->>L: completed，落 result_ref
    G-->>E: 同 run_id 继续下一轮
  else epoch 过期或 fence 已变
    G-->>C: 拒收（lease_expired），run 保持 paused
  end
  Note over G,L: 大于 4096 字符：先记 result_id + sha256，<br/>page 收齐并校验后才算工具终局
```

## 图 1 的两处简写

- 节点 `tool_calls` 的唯一键是 `(run_id, engine_tool_id)`，图上简写为 `tool_id`
  （账本状态机与重派约束见 `CONTRACT.md` §7）。
- 节点的终态集合是 `completed / expired / failed`，图上写“终局”以保行宽。

## 事实表 · 图 1 每个节点归谁

| 节点 | 状态 | 证据或出处 |
|---|---|---|
| 浏览器 / Asb.Api / SQLite | 已存在 | `dotnet/src/Asb.Api/ReadEndpoints.cs` |
| IIS in-process 且没有 Node | 已存在 | `ai-strategy-board/docs/iis-deploy.md:10` |
| `EnsureAdmin` 的读门控（身份必须继承） | 已存在 | `.../Asb.Api/WriteEndpoints.cs:208-211` |
| erix-agent 引擎与 `runToolLoop` | 已存在（库） | `erix-llm-kit/README_cn.md:424-427` |
| `executeTool` 归宿主、按 tool id 幂等 | 已存在（契约） | `README_cn.md:442`、`orchestrator.js:571-572` |
| `partialPersistence` 需 `stream: true` | 已存在（契约） | `orchestrator.js:958-960` |
| `appendUserTurn` 预写用户轮 | 已存在（入口） | `erix-llm-kit/src/store/append-user-turn.js:262` |
| 引擎不实施安全策略 | 已存在（声明） | `erix-llm-kit/README_cn.md:24` |
| 4096 / 120s / 300s 三个限制 | 已存在（CLI 层） | `erix-llm-kit/bin/mcp.js:10-12` |
| 平台全部节点（API、账本、worker、网关、SSE） | **未实现** | 本设计 `CONTRACT.md` §5~§10 |
| connector / toolManifest / 本机最终授权 | **未实现** | 本设计 `CONTRACT.md` §7~§8 |
| pi 经 MCP 连入（**验收探针**，不是租户） | **未实现**（能力已具备） | 本机已装 pi 的 MCP adapter；平台侧 `GET/POST /v1/mcp` 未写 |

## 图上故意没画的东西

- 队列与租约的实现细节（`fde-workshop` 已有的 claim + 租约 + fencing 谓词是候选复用件，
  不是本设计的既有组成（落点已裁决为本仓，见
  `DESIGN.md` §2）。
- 反代、LB、NAT 的空闲超时：值未现测，`CONTRACT.md` §7 只给了推导规则。
- 消费者面上**没有 WebSocket**：浏览器 ↔ `Asb.Api` ↔ 平台
  全走 HTTP + SSE（`CONTRACT.md` §5「载具」已裁决）；
  WS 只出现在连接器面。平台也不为消费者开 WS 端点。
- 审计与预算扣减的写路径（`CONTRACT.md` §10）：是横切，
  画进主图会盖掉数据流。
