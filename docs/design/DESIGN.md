## 取证边界

规则与线索只读；两份输入未改。
所有大文件均先定位，再按每段不超过 10 行定点读取。

- `AGENT-RULES.md:71-77`
  定位：§3.4 主键、ID 生成、时间字段约定。
- `evidence-pass1.md`
  定位：复验上一轮 14 条路径。
- `erix-llm-kit/README_cn.md:7-14`
  定位：headless、宿主责任、安全边界。
- `erix-llm-kit/README_cn.md:424-433`
  定位：runToolLoop 入口与生命周期。
- `erix-llm-kit/README_cn.md:442`
  定位：resume、待执行工具、工具幂等。
- `erix-llm-kit/README_cn.md:546-560`
  定位：observer 与事件通道。
- `erix-llm-kit/src/loop/orchestrator.js:571-580`
  定位：executeTool、partialPersistence、resume 类型。
- `erix-llm-kit/src/loop/orchestrator.js:958-960`
  定位：partialPersistence 必须搭配 stream。
- `erix-llm-kit/docs/host-consumer-contract.md:47-58`
  定位：partialPersistence 的位置与恢复语义。
- `erix-llm-kit/docs/host-consumer-contract.md:1029-1035`
  定位：partialPersistence 持久化部分文本。
- `erix-llm-kit/src/store/append-user-turn.js:191-214`
  定位：预写、dedupKey 与结清悬空 tool_use。
- `erix-llm-kit/src/store/append-user-turn.js:262-270`
  定位：appendUserTurn 的函数签名与校验。
- `erix-llm-kit/docs/mcp-design.md:5-11`
  定位：CLI MCP 客户端、单代理工具、零依赖。
- `erix-llm-kit/docs/mcp-design.md:44`
  定位：HTTP header 的 `!cat <path>`。
- `erix-llm-kit/docs/mcp-design.md:50-61`
  定位：超时、连接、截断和错误呈现。
- `erix-llm-kit/package.json:1-7`
  定位：npm 包名及 Node 引擎要求。
- `erix-llm-kit/bin/mcp.js:9-12`
  定位：MCP 版本、120s、300s、4096 常量。
- `erix-llm-kit/src/loop/note-prompt-hint.js:109-114`
  定位：MCP 工具参数语义仅在注释提及。
- `erix-llm-kit/src/loop/tool-result-ttl.js:279-287`
  定位：MCP 的 path、limit、offset 语义仅在注释提及。
- `erix-llm-kit/src/loop/run-snapshot-executor.js:20-26`
  定位：MCP 名称仅在注释中列举。
- `fde-workshop/README.md:1-10`
  定位：唯一运行时、PG、HTTP、claim 与租约。
- `fde-workshop/README.md:14-21`
  定位：席位/治理边界及业务代码状态。
- `fde-workshop/apps/mcp-dispatch/package.json:1-10`
  定位：既有 dispatch MCP 的职责和复用边界。
- `fde-workshop/apps/mcp-dispatch/src/jsonrpc.js:8-11`
  定位：stdout 是协议通道。
- `fde-workshop/apps/mcp-dispatch/src/httpClient.js:10-17`
  定位：传输失败不得伪装成空结果。
- `touwaka/lib/tool-manager.js:1216-1241`
  定位：MCP 调用传 userId 与 accessToken。
- `touwaka/server/controllers/stream.controller.js:56-63`
  定位：残留清扫按保守 TTL 处理。
- `ai-strategy-board/docs/iis-deploy.md:1-10`
  定位：IIS in-process，宿主没有 Node。
- `ai-strategy-board/dotnet/src/Asb.Api/WriteEndpoints.cs:208-216`
  定位：employees 读接口执行 EnsureAdmin。

上一轮 14 条线索全部现验，删掉 0 条。另按要求复验：
`bin/mcp.js:10-12` 与 `package.json` 同属已读路径。

执行 `grep -rin mcp /home/eric/projects/erix-llm-kit/src`，
仅有六处命中，分布在三个文件且均为注释：
`note-prompt-hint.js:111`、
`tool-result-ttl.js:282-283,292,297`、
`run-snapshot-executor.js:24`。
本次核验未发现 `src/` 中的 MCP 实现；命令没有输出实现代码。

`/home/eric/projects/AGENTS.md` 沿用上一轮记录为
`BLOCKED`；本轮依照可达面要求未访问它。规则判据取自
工作目录内的只读抄件，不以越界访问补证。

## 1. 目标与非目标

> 定位的权威表述在仓库根 `README.md`，本节只写目标与边界，
> 不复述定位（复述就会漂移）。

产品定义：用户登录后配置 agent、工具与预算，
由托管平台运行 agent，并安全调用用户环境中的工具；
外部系统可启动 session、续发消息并读取事件与终局。

工具只在用户控制的连接器内执行；模型和会话编排
由平台承担。平台不向公网开放用户环境端口。

不做：通用工作流/数字员工席位平台；云端代执行
用户的 shell 或文件工具；MCP 取代内部执行器；
承诺外部副作用 exactly-once；未获业务判据前
建设多租户、市场或多区域调度。

erix 明确是 headless 单任务引擎，宿主负责队列、
多角色编排、重试调度、reaper 与安全策略。
这条责任边界来自 README_CN 的定位与安全声明
（`erix-llm-kit/README_cn.md:7-14`）。

## 2. 仓库落点：已裁决 = 本仓 `agent-platform`

定位（用户裁决，唯一权威表述在仓库根 `README.md`）：
**让业务能以 HTTP 方式方便地集成 chatbot。**
因此平台的本体是 Agent API（HTTP + SSE）；连接器与 MCP
边界都为这个定位服务，可按 `§12` 的判据后置。

已接受的代价（新开仓必须自己长出来的东西）：独立的身份与
API key、数据库与迁移台账、调度与租约、部署与值守、备份与
告警；不借用 `fde-workshop` 的用户或配额模型。

接受条件（可复核，不是口号）：`§12` 的第 1~5 片门禁全部落在
本仓并通过，且第 6 片在首消费者仓通过。任一门禁没落地，
本仓不得声称「平台已可用」。

未选候选的理由留档（供日后重议，不是待办）：

- `fde-workshop`：README 自称「唯一运行时」，且已有一套
  claim + 租约调度；并入要先改它的边界，而不是另建第二套
  run 调度（`fde-workshop/README.md:1-10,21`）。它业务代码
  0 行，并入等于让本需求当它的第一个业务切片。
- `touwaka`：需在已跑着的 9,293 行核心之外再开一套身份与
  账本；其清扫 TTL 不能替代持久化工具账本
  （`touwaka/lib/tool-manager.js:1236`；
  `touwaka/server/controllers/stream.controller.js:56-58`）。
- `erix-llm-kit`：引擎包；塞进用户、API、DB、队列会让库
  越出 headless 边界（`erix-llm-kit/README_cn.md:7-14`）。
- 嵌入 `ai-strategy-board`：把平台焊死在第一消费者上，且
  不自然支持经 MCP 接入的外部 agent。

## 3. 分层与职责

- 控制面：账号、API key、agent 版本、工具授权、
  预算、session/run 元数据。归平台。
- 数据面：专用 Agent API、SSE、队列消费者、
  erix 调用、事件与 transcript 持久化。归平台。
- 治理面：服务端白名单裁剪、scope、预算扣减、
  审批、审计和撤销传播。归平台；erix 不实施
  安全策略，调用方负责
  （`erix-llm-kit/README_cn.md:24`）。
- 连接器：用户环境中主动拨出的守护进程；
  发现本地工具、校验参数、执行工具、缓存待交
  结果。归用户；平台不能直接访问该环境。

执行器是平台内的结构化函数端口，不是 MCP 服务。
MCP 只用于边界适配：连接器可把用户本地 MCP
`tools/list` 映射为 manifest/`tools/call` 映射为
本地执行；平台另提供 MCP server 给外部 agent。
引擎到执行器不经 MCP。erix 的 MCP 客户端属于
CLI，设计为单一代理工具，且 `src/` 无实现；
本平台应由独立边界适配器实现，不能假定库内
已有 MCP client（`erix-llm-kit/docs/mcp-design.md:5-11`；
`erix-llm-kit/src/loop/note-prompt-hint.js:111`；
`erix-llm-kit/src/loop/tool-result-ttl.js:282-283`；
`erix-llm-kit/src/loop/run-snapshot-executor.js:24`）。

首消费者是 ai-strategy-board 页面内问答：浏览器用
自己的 cookie 连自己的后端，后端持平台 key 并逐帧
转发 SSE；**消费者面是 HTTP + SSE，该后端不引入
WebSocket**（它不执行工具，因此也不是连接器）。

pi **不是第二消费者，而是 MCP 边界的验收探针**：它跑在
本机、与平台同 owner 同 key 同信任域，只能用来证明
边界协议对外可用，**不计入租户**。把它算作消费者会让
「第二个消费者已出现」这条判据永久为真，闸门等于常开。
另有一条风险要写住：pi 起平台 session、其连接器又拨回
同一台机器与同一批路径，构成同信任域嵌套执行，预算与
allowlist 必须按两条独立消耗计。

## 4. Session 与 run 映射

一个 session 是一串 run，不是一个长期运行的
`runToolLoop`。每条新用户消息创建新 `run_id`；
resume 则复用被中断 run 的 `run_id`。session
保存序列、当前 run 与完整对话，run 保存单轮
引擎状态、用量、快照和终局。

新消息先由平台事务写入消息和幂等记录，再由
worker 取出并把会话历史投影为本次 run 的输入。
在执行前调用官方入口
`appendUserTurn(store,{key,text,messageId})`；
`key` 使用该 run 的 transcript 视图键，
`messageId` 稳定绑定 API 幂等键。该入口会幂等
预写用户轮，并先结清尾部悬空 `tool_use`
（`erix-llm-kit/src/store/append-user-turn.js:191-214,262-270`）。

`store` 由平台实现并落平台数据库；adapter 把
run transcript、快照与 partial recovery 行映射到
数据库，不把唯一副本留在 worker 本地。
erix 的 `config.run.resume:true` 配合 `store` 和
原 `config.run.runId` 恢复 transcript、运行状态、
快照和待执行工具；
宿主 `executeTool` 必须按 tool id 幂等，不能声称
外部副作用 exactly-once
（`erix-llm-kit/README_cn.md:442`）。

开启 `config.run.partialPersistence` 时必须同时
开启 `config.run.stream:true`；它保存濒临失败的部分文本，
供 resume 复用，不是重试策略
（`erix-llm-kit/src/loop/orchestrator.js:958-960`；
`erix-llm-kit/docs/host-consumer-contract.md:47-58,1029-1035`）。

worker 租约过期后，平台 reaper 以数据库中的
同一 run_id 和 store 执行 resume；先恢复工具账本，
再继续引擎。连接器掉线不能由 WS 断开推断工具
未执行。此重启、reaper、fencing 均归平台，
不是 erix 的职责（`erix-llm-kit/README_cn.md:7-14,442`）。

## 11. 部署形态

平台为 Node 常驻服务，前置反代负责 TLS、路由、
限流、WS upgrade 与 SSE 转发；持久状态全在数据库，
因此反代不要求粘性会话。运行时 Node 版本须满足
erix 包声明的 Node `>=22`
（`erix-llm-kit/package.json:6-7`）。

WS 路径要求反代允许 upgrade、保持双向帧、
关闭连接缓冲，并按实测 idle timeout 配置读写
超时。SSE 路径要关闭响应缓冲、透传 event-stream，
并让读超时大于应用 heartbeat 间隔。

long-poll 降级不经过 WS upgrade；反代应允许长
请求并把上游超时设得大于一次 claim 的 wait
窗口。到期返回空闲而非错误；客户端用同一
`claim/complete` 语义重试。超时值均由实际部署
测量推导，不在本文伪造常数。

连接器不能要求用户环境安装 Node。IIS 反例是
ASP.NET Core in-process 且没有 Node
（`ai-strategy-board/docs/iis-deploy.md:1-10`）。
因此线协议须语言中立；首个 Windows 消费环境
应可用独立 .NET Worker Service 作连接器，
不把生命周期绑在 IIS 应用池内。

## 12. MVP 切片与押后

以下是实现后必须存在的可执行门禁；测试文件
随对应切片创建，不以本设计文档冒充已实现。

**门禁归属**：第 1~5 片归本仓 `agent-platform`；第 6 片归
首消费者仓 `ai-strategy-board`；第 7 片（MCP 边界探针）
押后，见本节末的押后清单。

- 身份与 session API：运行
  `node --test test/api-sessions.test.js`。
  断言有效 scope 可建 session；无 scope 为 403；
  同幂等键同响应，异 payload 为 409。
- erix run adapter：运行
  `node --test test/session-run-resume.test.js`。
  fake provider 完成两轮；杀 worker 后原 run_id
  resume；同一 messageId 仅出现一次。
- 连接器 long-poll：运行
  `node --test test/connector-long-poll.test.js`。
  两个 claim 不得拿到同一有效 lease；
  过期 lease 的旧 epoch complete 必拒绝。
- 工具授权及分页：运行
  `node --test test/tool-manifest-pages.test.js`。
  断言服务端采用三方交集；4097 字符结果分段后
  SHA-256 一致，越权工具在执行前拒绝。
- WS：运行
  `node --test test/connector-ws.test.js`。
  断网重连后先对账原 call，再领新活；
  与 long-poll 输出相同 call_id 和终局。
- 首消费者：运行
  `dotnet test dotnet/tests/Asb.Tests/Asb.Tests.csproj`
  `--filter FullyQualifiedName~AgentStreamProxy`。
  断言 cookie 用户可经服务端代理拿到流式 SSE：首条
  `text.delta` 的时间戳必须明显早于 run 终局（否则
  就是被整块缓冲了，等于没有流式）；浏览器取消必须
  传播到上游；API key 不出现在浏览器响应或页面脚本。
  注意这是 `Asb.Api` 的**第一个流式端点**，仓内现无
  任何逐帧 flush 的先例。
- pi MCP 边界探针（**押后，非 MVP**）：运行
  `node --test test/agent-mcp-probe.test.js`。
  tools/list 只暴露授权 agent；tools/call 返回
  session_id，随后能从同一 Agent API 取终局；
  探针产生的 session 在审计里带探针标记。

押后项均要求有事实触发：

- 平台作 MCP server（`/v1/mcp`）：MVP 只做 Agent API
  （HTTP + SSE）。判据是出现一个**别的 owner 的系统**
  要把平台 agent 当工具调；在那之前不实现 MCP server。
- 多租户：判据是出现第一个**非本人 owner** 的 API key
  且其产生至少一个生产 session；pi 这类同 owner 的本机
  探针不计入。满足后再评估隔离承诺，并补跨用户
  session、connector、key 三种越权测试。
- 人工审批工作流：先有真实工具调用命中需审批
  策略的审计记录；再定义审批角色和超时结果。
- 自动重试策略：先用故障注入证明具体故障会
  造成可恢复损失；以无重复副作用的断言定范围。
- 多区与水平分片：先有压测证明单库或单队列
  达到已批准的容量/延迟阈值，再基于测量设计。
- 工具市场与跨用户共享：先出现两个独立 owner
  明确要求共享同一工具，并完成身份授权评审。
