!P1 apd/1 | 读法: 一行=一断言; '|'后为正文; 以'+
+ '开头=上一行续行(用空格拼接); ';'=AND; 前缀'*'=未验证
!P2 证据 | (p:l-l)=盘上文件路径:行, 相对 ~/projects; 行号是 261121 当日事实,
+ 开工须现验
!P3 种类码 PR=定位 DN=裁决 AG=反目标 AC=角色 LY=分层 RL=规则 EN=实体 FL=数据流
+ ST=状态机 PF=协议帧
!P4       GT=可跑门禁 DF=押后(挂触发) OQ=未决 UN=未验证
!P5 缩写 pf=本仓agent-platform cn=消费者(业务方) cnb=消费者后端 cx=连接器
+ ag=agent定义 ss=session
!P6       rn=run tc=tool_call eng=erix-agent(引擎库) asb=ai-strategy-board fdw=fde-workshop
+ twk=touwaka
!P7       k=平台API key ms=短期票据 idem=幂等
!P8 证据路径别名 E/=erix-llm-kit/ F/=fde-workshop/ T/=touwaka/ A/=ai-strategy-board/
+ epoch=lease_epoch fence=fence_epoch ss_id/rn_id/call_id
PR1 定位=让业务以 HTTP 方式方便地集成 chatbot; 本体=AgentAPI(HTTP+SSE);
+ 权威表述在 pf/README.md
PR2 集成的难度=产品的 KPI; 建议判据* 见 GT9
AG1 不做 通用工作流/数字员工席位平台; 替用户代执行 shell 或文件工具; 用
+ MCP 取代内部执行器;
AG2  承诺外部副作用 exactly-once; 无事实判据的多租户/市场/多区域调度
AC1 角色 = 平台owner(建 ag 与 k) | cnb 服务主体(持 k) | 浏览器用户(带 cn 的
+ cookie) |
AC2  connector 凭证(独立, 绑单个 connector, 不接受用户 k) | 审批人(approval:write) |
+ 平台运维(reaper/resume)
DN1 落点=新开仓 pf; 已接受代价=自建身份与 k/DB
+ 与迁移台账/调度与租约/部署与值守/备份与告警;
DN1a  不借 fdw 的用户与配额模型
DN1b 接受条件(可复核)=GT3..GT7 全在 pf 通过 且 GT8 在 asb 通过; 任一未落地则 pf
+ 不得声称已可用
DN2 未选候选留档: fdw(自称唯一运行时, 已有一套 claim+租约, 业务代码 0 行
+ (F/README.md:1-10,21))
DN2a  twk(已有 9293 行核心, 需再开一套身份与账本; 其清扫 TTL 不能替代持久化
+ tc 账本
DN2b    (T/server/controllers/stream.controller.js:56-58))
DN2c  eng(引擎包; 塞进用户/API/DB/队列会越出 headless 边界 (E/README_cn.md:7-14))
DN2d  嵌入 asb(把平台焊死在首消费者; 不自然支持经 MCP 接入的外部 agent)
DN3 消费者面载具=HTTP+SSE; 平台不为消费者开 WebSocket; WS 只在 cx
+ 面(它需服务端反向派发且用户环境不可入站)
DN4 可靠性=盘上账本, 不是 socket; 同一结论适用于消费者面与 cx 面
DN5 pi 不是第二消费者, 而是 MCP 边界的验收探针(同 owner 同 k 同信任域);
+ 算作租户会让
DN5a  「第二个消费者已出现」这条判据永久为真, 闸门等于常开
LY1 控制面=账号,k,ag 版本,工具授权,预算,ss 与 rn 元数据 → pf 所有
LY2 数据面=AgentAPI,SSE,队列消费,eng 调用,事件与 transcript 持久化 → pf
LY3 治理面=服务端白名单裁剪,scope,预算扣减,审批, 审计,撤销传播 → pf; eng
+ 不实施安全策略, 责任在调用方
LY3a  (E/README_cn.md:24)
LY4 执行器=pf 内结构化函数端口(非 MCP); eng 的 MCP 客户端在 CLI 层 bin/mcp.js(874
+ 行), src 内无实现,
LY4a  仅 3 个文件的注释提到 MCP 工具名语义 (E/docs/mcp-design.md:5-11)
LY5 工具真执行在 cx(用户环境); cx 主动拨出, 不需要入站端口
LY6 队列/多角色编排/重试调度/reaper/安全策略 全归 pf(eng 明文推给宿主)
+ (E/README_cn.md:7-14)
EN1 ss = 一串 rn, 不是一个长期跑着的 runToolLoop; 每条新 user 消息起新 rn_id;
+ resume 复用被中断 rn 的 rn_id
RL1 新消息先由 pf 一个事务写[消息+幂等记录+rn 入队]; worker 取出; 执行前调
+ eng 官方入口
RL1a  appendUserTurn(store,{key,text, messageId}): 幂等预写用户轮,
+ 且落盘前先结清账本尾部悬空 tool_use
RL1b   (E/src/store/append-user-turn.js:262)
RL2 resume=true 配 store 与原 runId 可恢复 transcript/运行状态/run snapshot/待执行 tc;
RL2a  宿主 executeTool 必须按 tool id 幂等; 循环不保证外部副作用 exactly-once
RL2b   (E/README_cn.md:442)
RL3 partialPersistence 必须同时 stream:true; 语义=持久化濒死文本供 resume 复用,
+ 不是重试策略
RL3a  (E/src/loop/orchestrator.js:958-960)
RL4 store 由 pf 实现并落 pf 库; 唯一副本不得留在 worker 本地
RL5 worker 租约过期 → pf reaper 用同 rn_id + store 执行 resume; 先恢复 tc
+ 账本再续引擎
EN2 API = POST /v1/keys(明文仅回显一次) | DEL /v1/keys/{id}(撤销并终止其 ss) | POST|GET
+ /v1/agents |
EN2a  POST /v1/sessions | POST /v1/sessions/{id}/messages | GET /v1/sessions/{id} |
EN2b  GET /v1/sessions/{id}/events(SSE, seq 游标) | POST .../resume | POST .../abort |
EN2c  POST .../approvals/{aid} | GET|POST /v1/mcp(押后 DF1) | GET /v1/connectors/ws |
EN2d  POST /v1/connectors/claim | POST /v1/connectors/complete | POST /v1/connectors/frames
RL6 管理面(/keys,/agents)=登录 cookie + CSRF; AgentAPI=Bearer k; ss
+ 所有权不得由请求体覆盖
RL7 k 作用域 = agent:read,agent:write,session:create,session:read,message:write,session:resume,
RL7a  session:abort,approval:write; 每个端点另校 ss owner 与资源状态
RL8 所有 POST 写操作必带 Idempotency-Key; 作用域=(owner,method,route 模板,key); pf
+ 持久化 payload hash+
RL8a  状态码+响应体; 同 key 同 payload 重放原响应, 异 payload=409
+ idempotency_conflict;
RL8b  建 ss 的重放必须回原 ss_id/rn_id, 不得再排一次任务; 追加消息的 key
+ 同时是稳定 messageId
RL9 错误码 = invalid_request,unauthorized,scope_denied,not_found,conflict,idempotency_conflict,
RL9a  lease_expired,quota_exceeded, rate_limited,internal_error; details
+ 不含密钥与未授权工具参数
RL9b  传输失败不得返回成功形状的空结果 (F/apps/mcp-dispatch/src/httpClient.js:10-17)
RL10 SSE: 每事件带 session 内单调 seq; 先写 session_events 再发; id=事件ID; 重连用
+ Last-Event-ID 或 ?after=;
RL10a 游标过期发 stream.reset + 当前快照引用; 事件名是 pf 稳定契约,
+ 不透传全部引擎事件;
RL10b 投影源 = onDelta(text.delta), onEvent round_start, onRound/round_end,
+ onToolCall+tool_use(tool.call),
RL10c  onUsage(usage), cx progress/result, 状态迁移(run.state), 终局(run.completed|failed|
+ aborted)
RL11 流式三硬规: 每帧写完立即 flush;
+ 上游用「拿到响应头即返回」的读取方式不整块缓冲;
RL11a  pf 周期发注释行作心跳, 周期由现测最短空闲超时推导(禁写常数)
RL11b 浏览器关闭后的命必须显式选定: 传播 abort(省钱) 或 留着供续读;
+ 默认泄漏=白烧额度
ST1 queued → running(worker claim) | aborted | failed(不可恢复输入)
ST2 running → waiting_tool | waiting_approval | paused(可恢复故障) | completed | failed |
+ aborted
ST3 waiting_tool → running(结果对账成功) | waiting_approval |
+ paused(租约过期且结果未知) | failed | aborted
ST4 waiting_approval → running(有权 reviewer 批准) | failed(拒绝) | aborted |
+ paused(等待超限)
ST5 paused → queued(有权主体 resume) | aborted; 不持有 worker 与 tc 租约
ST6 completed|failed|aborted = rn 终态; 追加新 user 消息 → queued(起新 rn)
RL12 每次迁移先提交 DB 与事件账本, 再发 SSE
RL13 掉线语义(每格必答): SSE 断开不取消 rn; worker 失联由 reaper 同 rn_id resume;
+ cx 断开不得推断 tc 未执行;
RL13a  撤销或 abort 后晚到的 cx 结果因 epoch 过期被拒收
PF1 hello C→S(connector_id,manifest_version) | grant S→C(身份,授权范围,manifest 对账结
+ 果)
PF2 toolManifest C→S(完整 tool_id,描述,inputSchema,读写级别,manifest_version,hash)
PF3 claim 双向(mode=new|reconcile → call_id,tool_id,input,lease_until,epoch) | progress
+ C→S(call_id,epoch,
PF3a  progress_seq,阶段码,非敏感摘要) | result C→S(call_id,epoch,success|error,bytes,
+ chars,摘要)
PF4 renewLease C→S(call_id,epoch) | ping 双向(nonce,最近已确认 frame_id) | page
+ 双向(大结果分页)
RL14 所有帧带 frame_id,protocol_version,connection_id; 认证只在握手 header 或 cx 凭证;
RL14a  认证与派发分离, 派发帧另带稳定 call_id 与 epoch
RL15 载具=WS 主 + long-poll 降级(/claim, /complete,/frames),
+ 共用同一套帧/ID/状态/fencing/错误语义;
RL15a  claim 的 wait 到期=暂无工作, 不代表失败; WS 只降低延迟
RL16 心跳 H 必须显著小于路径上最短空闲超时 T_idle 且小于租约 TTL L; T_idle
+ 须现测;
RL16a  断连日志必须打印 connection_id, 上一帧时间, 断开时间, 距上一帧间隔
RL17 300s 与 120s 只是 eng CLI 的 MCP 载具约束(HTTP/stdio), 不是 WS 存活时间,
+ 不用作租约 TTL;
RL17a  4096 同属该约束 (E/bin/mcp.js:10-12; E/docs/mcp-design.md:55-61)
RL18 tc 账本: 每个逻辑 tools/call 一行, 唯一键 (rn_id, engine_tool_id); 状态 pending
+ → issued(lease_until)
RL18a  → completed | expired | failed; 每次 claim/renew 递增 epoch 并返回 fencing token
RL19 到期先记 expired; 仅当重连对账证明未执行且同一 tool_id 可幂等重试,
+ 才在事务内回 pending 并抬 epoch;
RL19a  否则 rn 保持 paused; 不得为重试复制逻辑 tc 行
RL20 重连固定顺序 hello→grant→toolManifest→grant→claim(mode=reconcile)→对账完毕
+ →普通 claim;
RL20a  manifest 每次全量重发(禁按 hash 未变跳过); 移除的工具不再新 claim, 已发
+ lease 按原快照校验至终结;
RL20b  本地执行状态不明则暂停, 禁冒充空队列
RL21 结果 >4096 字符: result 先提交 result_id,字符数,UTF-8 字节数,sha256,首 cursor,
+ 禁截断当成功终局;
RL21a  接收端用 opaque cursor 取页, 按 Unicode 字符边界切, 每页 <=4096 字符;
+ 收齐并校 hash 后一次性入账;
RL21b  未收齐不得把片段交给模型; cx 须把 spool 持久化到收到最终确认
RL22 模型可见工具集合 严格等于 = ag 白名单 ∩ MCP tools/list ∩ session_grant;
RL22a  交集/参数 schema/grant 校验全在 pf 服务端; 未授权工具不得进 eng 的 tools
+ 定义; 禁依赖模型自行守约
RL22b  cx 原生工具若非 MCP, 其 manifest 即 tools/list 的等价能力快照
RL23 cx 执行前再校: 规范化路径 ∈ allowlist; 读/写/删分别授权(缺省只读); shell
+ 与任意命令缺省关闭;
RL23a  重校参数类型/长度/路径/manifest 版本; connector_id,epoch,tool_id 必须匹配
RL24 方向不能反: 文件与 shell 的真实权限在用户环境; 用户须把 pf
+ 当不可信调用方;
RL24a  pf 服务端裁剪不能替代 cx 本机最终授权; 策略只放 pf 则恶意或缺陷 pf
+ 仍可请求任意本地能力
RL34 MCP 只出现在跨信任边界处(用户自定义工具接入 pf; pf 把 ag 暴露给外部
+ agent); 引擎→执行器一跳不经 MCP;
RL34a  eng 的 MCP 是单代理工具设计, 用它每次多 1~2 轮往返, 小工具面是纯亏
+ (E/docs/mcp-design.md:5-11)
RL35 pi = 探针不是租户; 风险要写住: pi 起 pf ss 后其 cx
+ 又拨回同一台机器同一批路径 = 同信任域嵌套执行,
RL35a  预算与 allowlist 必须按两条独立消耗计
EN3 表 = users, api_keys, agents, agent_versions, connectors, tool_manifests, sessions, runs,
EN3a  session_messages, transcript_entries, tool_calls, tool_call_pages, session_events, approvals,
EN3b  idempotency_records, audit_records
RL25 主键一律 VARCHAR(32) 字符串; newId(prefix)=前缀+newID(16) 约 20 字符; 31
+ 字符集(去 0o1il);
RL25a  时间戳用该字符集进制转换编码(禁字符替换式混淆, 不保序); 严格递增
+ =字典序即生成序;
RL25b  按随机段长度分桶; 时钟回拨沿用上一时间戳; 时间字段由应用侧写 UTC,
+ DDL 不写 DEFAULT CURRENT_TIMESTAMP
RL25c  实现须过同 ms >=5000 严格递增/不同随机段长度各自递增/回拨后仍递增
+ 三条断言
RL26 ID 前缀 usr,key,agt,av,con,tmf,ses,run,msg,trn,tcl,tcp,evt,apr,idem,aud;
RL26a  实现前先登记进 pf/docs/design/data-model.md(该文件未建, 第一片实现时建)
RL27 唯一键与索引: api_keys(hash); tool_manifests(connector_id,version); runs(session_id,seq)
+ 唯一 +
RL27a  按(state,lease_until) 扫租约; session_messages(session_id,seq);
+ transcript_entries(session_id,seq)+
RL27b  (rn_id,seq); tool_calls(rn_id, engine_tool_id) 唯一 + (connector_id,state,lease_until)
+ 领活扫描;
RL27c  tool_call_pages(call_id,page_no); session_events(ss_id,seq) 作 SSE 游标;
RL27d  idempotency_records(owner,route,key); 审计按 owner_id,created_at,ss_id 建索引
RL28 DB 产品未选型; 表设计对 DB 中立; event 与 run 的 seq 是会话内序号,
+ 不作主键
RL29 k 只存服务端 HMAC-SHA256 hash + 非秘密 key_id; 明文仅创建时回显一次;
+ 常量时间比较; 支持服务端 pepper 轮换
RL30 撤销传播 5 步: (1) 事务标 revoked + 写审计 (2) 查该 k 绑定的非终态 ss, 写
+ abort_requested 并递增 fence
RL30a  (3) 唤醒 worker; worker 每轮与每次派发前校 k 状态并触发 abort (4) cx 的
+ renewLease/result 校 fence 与
RL30b   k 状态, 旧 epoch 拒收 (5) 已开 SSE 收 run.aborted 后关闭; 失联 worker 由
+ reaper 终结,
RL30c   不得凭重连复活被撤销的 rn
RL31 三类预算彼此独立: token(每 rn 的 input/output/total, 累自 eng usage 事件) |
RL31a  次数(k 的 API 请求数, ss 的 rn 数, rn 的 tc 数) | 字节(API 请求体, cx
+ 输入输出, SSE 事件, 累计结果存储)
RL31b  耗尽转 paused 或 failed 由 ag 定义决定; 禁静默截断后报告完整成功
RL32 审计字段 = actor_id, api_key_id, 以谁身份(owner/ss owner), action, ag_id, ss_id, rn_id,
+ tool_id,
RL32a  connector_id, 请求与结果字节数, 是否截断, 耗时, 结局, 错误码, request_id,
+ IP, created_at;
RL32b  敏感正文只存受控引用或 hash
LY7 pf = Node 常驻服务(eng 声明 node>=22 (E/package.json:6-7)); 前置反代管
+ TLS/路由/限流/upgrade/SSE
LY7a  持久状态全在库 → 反代不要求粘性会话
LY7b  WS 路径要允许 upgrade+保持双向帧+关连接缓冲; SSE
+ 路径要关响应缓冲+透传 event-stream+读超时>心跳间隔;
LY7c  long-poll 要允许长请求且上游超时>一次 claim 的 wait 窗口;
+ 所有超时值由部署实测推导, 本文不伪造常数
LY8 cx 不得要求用户环境装 Node; 反例=asb 生产是 IIS in-process 且没有 Node
LY8a   (A/docs/iis-deploy.md:10) → 线协议须语言中立; Windows 侧 cx 用独立 .NET Worker
+ Service,
LY8b   不把生命周期绑进 IIS 应用池
LY9 cn 接入形状(=定位的落点): 浏览器用同源 cookie 连自己的后端(同源
+ EventSource 可用, 不需自定义 header);
LY9a  cnb 持 k 做逐帧转发流式代理 + 取消传播 + 维护「cn 用户 ↔ pf ss」映射;
+ cnb 不是 cx(它不执行工具)
LY9b  已核实事实: asb 的 ARR/URL Rewrite 反代方案已废弃, 路径内无反代层
LY9c   (A/docs/iis-deploy.md:4; A/docs/ops.md:205); 全仓当前无任何流式端点
LY9d   (唯一命中 MemoryStream) → SSE 对它是新能力; /api/employees 读有 admin 门控
LY9e   (A/dotnet/src/Asb.Api/WriteEndpoints.cs:208-211); 实测 /api/strategy=44942B ≈1.3万token
LY9f   (11 分类/19 项目/27 里程碑/18 action/14 员工) →
+ 页面上下文可直接由前端已加载 payload 上送
FL1 浏览器(cookie) → cnb → pf AgentAPI(POST 起 ss / GET events) → worker → eng
+ runToolLoop → executeTool →
FL1a  tc 账本 → cx 网关 → cx 本机 allowlist → 本地能力(文件系统读写|本地 MCP
+ server)
FL2 事件流: eng 观察钩子 → session_events(先写) → SSE → cnb 逐帧转发 →
+ 浏览器
FL3 cx 面: 拨出 WS 或 long-poll; 大结果走 page; 结果入账后回到引擎下一轮
FL4 横切: key 撤销 → worker 每轮校验 + 网关拒旧 epoch; reaper → 同 rn_id resume;
+ 审批 → waiting_approval
GT3 pf: node --test test/api-sessions.test.js — 断言 有效 scope 可建 ss; 无 scope=403;
GT3a  同幂等键同响应; 异 payload=409
GT4 pf: node --test test/session-run-resume.test.js — fake provider 跑两轮; 杀 worker 后同
+ rn_id resume;
GT4a  同一 messageId 在账本里仅出现一次
GT5 pf: node --test test/connector-long-poll.test.js — 两个 claim 不得拿到同一有效 lease
+ ;
GT5a  过期 lease 的旧 epoch complete 必被拒
GT6 pf: node --test test/tool-manifest-pages.test.js — 服务端取三方交集; 4097 字符结果
+ 分页后 sha256 一致;
GT6a  越权工具在执行前被拒
GT7 pf: node --test test/connector-ws.test.js — 断网重连先对账原 call 再领新活; 与
+ long-poll 输出同 call_id
GT7a  与同终局
GT8 asb: dotnet test dotnet/tests/Asb.Tests/Asb.Tests.csproj --filter
+ FullyQualifiedName~AgentStreamProxy —
GT8a  断言含 GT1, 且 k 不出现在浏览器响应或页面脚本; 这是 Asb.Api 的第一个
+ 流式端点
GT1 流式判据(通用): 首条 text.delta 的时间戳明显早于 rn 终局; 拔客户端后按
+ Last-Event-ID 重连,
GT1a  缺失帧必须全补且 seq 无空洞(否则等于没有流式)
GT9 接入成本判据*(待批): asb 侧改动 = 一个前端聊天组件 +
+ 一个后端流式代理端点, 含测试 <= 400 行
GT10 押后(探针): node --test test/agent-mcp-probe.test.js — tools/list 只暴露授权 ag;
+ tools/call 返 ss_id 且
GT10a 能从同一 AgentAPI 取终局; 探针产生的 ss 在审计里带探针标记
DF1 pf 作 MCP server(/v1/mcp) 出 MVP; 触发=出现一个别的 owner 的系统要把 pf 的 ag
+ 当工具调
DF2 多租户 出 MVP; 触发=出现第一个非本人 owner 的 k 且其产生 >=1 个生产 ss;
+ 同 owner 的本机探针不计入;
DF2a  满足后再评估隔离承诺并补 跨用户 ss/connector/k 三种越权测试
DF3 连接器是否进 v1 未定(见 OQ2); 若出 v1 则 GT5,GT7 与 RL20,RL21 的测试一并后置
DF4 人工审批工作流; 触发=先有真实 tc 命中需审批策略的审计记录
DF5 自动重试策略; 触发=故障注入证明具体故障会造成可恢复损失, 并以无重
+ 复副作用的断言定范围
DF6 多区与水平分片; 触发=压测证明单库或单队列已达已批准的容量/延迟阈
+ 值
DF7 工具市场与跨用户共享; 触发=两个独立 owner
+ 明确要求共享同一工具且完成身份授权评审
DF8 消费者面 WS 多路复用; 触发=实测 并发活跃 ss × 每 ss 一条上游连接 逼近
+ IIS/应用的连接或线程上限
OQ1 身份代演方式(挡 RL6..RL11 所在 API 鉴权节定稿): A=签名头(X-Act-As-User + HMAC)
+ 且 pf 显式授予该 owner
OQ1a  代演能力并写审计; B=cnb 为每 ss 换发短期绑用户票据; B 隔离更干净,
+ 代价=多一次往返 + 一张票据表;
OQ1b  不选则审计里「以谁的身份执行」失真且 admin 门控无从判定; 拍板人=pf
+ 负责人 + asb 负责人
OQ2 连接器与 MCP 边界是否进 v1: 按定位建议出 v1(v1 只做 pf
+ 内工具=服务端直调业务 API); 拍板人=用户
OQ3 待确认: k 签发责任与用户映射; transcript/审计/tc
+ 结果的保留期限与删除义务(隐私);
OQ3a  反代/LB/NAT 最短空闲超时须运维现测; Windows 侧 .NET cx
+ 的安装/服务账号/升级/防火墙须 Windows 负责人确认
UN1 本机全栈当前没有任何 WebSocket 在跑(twk 无 ws 依赖, eng 无实现); WS
+ 覆盖面属未验证
UN2 GT9 的 400 行是我提出的数字, 未获认可; 未定则「方便」永真
UN3 预算数值, 审批角色, DB 产品, 心跳与租约常数 均未定, 不写成事实
UN4 所有引用行号取自 261121 的开发机盘上状态; 实现开工须按当前盘重验
!CHK lines=298 bytes=19672 sha8=bb9c6874 ids=95 asserts=182
