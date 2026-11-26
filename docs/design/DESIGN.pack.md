!apd/3 tok-lang; 1 line=1 assert=<ID><SPC><facets>; facet sep ';' clause sep ','
!cont line=tail of the assert above, joined by CONCATENATION(a break at a SPC keeps that SPC as 
!the
! parent line tail, so join is lossless; no SPC added on join)
!OP =means ==strict-eq >then|implies|next-state <needs|guarded-by @done-by|stored-at %precedes
!! not-with/forbidden !not &and |or +must !!must-not ?undecided|TBD ~approx #count *unverified
!IDkind PR pos DN decision AG anti-goal AC actor LY layer RL rule EN entity FL dataflow ST states
! PF frame GT runnable-gate DF defer(w/ trigger) OQ open UN unknown
!ev (path:lines)=on-disk fact rel ~/projects; nums=261121 snap -> re-verif%impl
!code pf=this repo agent-platform | cn consumer(biz) | cnb cn bend | cx connector | ag agent def
! ss session | rn run | tc tool_call | eng erix-agent lib | asb ai-strategy-board | fdw 
!fde-workshop
! twk touwaka | k pf api key | ms ticket | idem idempotency | AA AgentAPI | V=/v1/ | 
!S=/v1/sessions
! t/<n> = pf gate cmd: node --test test/<n>.test.js | ev roots E/=erix-llm-kit/ F/=fde-workshop/
! T/=touwaka/ A/=ai-strategy-board/ | epoch=lease_epoch fence=fence_epoch | ids 
!ss_id,rn_id,call_id
!abbr svc wl authz authn appr aud txn uk idx hb lp cur ttl err req resp impl prop disp rec exec 
!trim
! ordr dup thr env L=code-lines w/o RT=round-trip meas:=measured verif:=verified ?known=unknown
! res=final result snap=snapshot ep=endpoint capab=capability bend/fend=back/frontend indep=indep
! recond=reconciled authzd=authorized cred=credential sched=sched orch=orch mux=multiplex 
!unsec=unsecured
! obfusc=obfuscation lexic=lexicographic thres=threshold cmp=component contra=counter-example 
!repl=replace inb=inbound
PR1 pos=biz integrates chatbot easily over HTTP; body=AA(HTTP+SSE); auth-text@pf/README.md
PR2 integration difficulty==product KPI; suggested gate* ->GT9
AG1 !! build general-workflow|digital-employee-seat platform; exec shell|file-tools@user; MCP 
replaces internal engine->exec hop
AG2 !! promise external side-effect exactly-once; multi-tenant|market|multi-region sched w/o 
fact-gate
AC1 actors=pfowner(makes ag&k)|cnb svc principal(holds k)|browser user(carries cn cookie)
AC2 |cx cred(own secret, bound 1 cx, !! accept user k)|approver(approval:write)|pf 
ops(reaper/resume)
DN1 land=new repo pf; accepted cost=own identity&k, DB, migration ledger, 
sched&lease,deploy&oncall, backup&alert
DN1a !! borrow fdw user&quota model
DN1b accept-cond(re-checkable)=GT3..GT7 all pass@pf&GT8 pass@asb; any miss>pf !! claim usable
DN2 rejected kept: fdw(self-decl only runtime, already has claim+lease, 0 biz 
L(F/README.md:1-10,21))
DN2a twk(9293 core L, needs new identity+ledger; its sweep TTL un-repl durable tc ledger
DN2b (T/server/controllers/stream.controller.js:56-58)
DN2c eng(lib; stuffing user|API|DB|queue@it>past headless boundary(E/README_cn.md:7-14))
DN2d embed asb(welds pf to 1st cn; un-natural@external agent joining via MCP)
DN3 cn carrier=HTTP+SSE; pf !! open WS to cn; WS only@cx(needs svc->client disp&user env un-inb)
DN4 reliability=on-disk ledger, ! socket; same verdict@cn face&cx face
DN5 pi !=2nd cn,==MCP-boundary acceptance probe(same owner, k, trust domain); count-as-tenant>
DN5a gate "2nd cn appeared" always true>gate always open
LY1 control=accts,k,ag versions,tool authz,budget,ss&rn metadata>pf owns
LY2 data=AA,SSE,queue consume,eng calls,events&transcript persist>pf
LY3 gov=svc wl trim,scope,budget debit,appr,aud,revoke prop>pf; eng ! enforce sec 
policy,duty@caller(E/README_cn.md:24)
LY4 exec=structured fn port@pf(! MCP); eng MCP client only@CLI bin/mcp.js(874 L), src ! impl,
LY4a only 3 files' comments mention MCP tool-name semantics(E/docs/mcp-design.md:5-11)
LY5 tools really exec@cx(user env); cx dials out, no inbound port needed
LY6 queue|multi-role orch|retry sched|reaper|sec policy all@pf(eng pushes to host 
explicitly(E/README_cn.md:7-14))
EN1 ss=seq rn, ! 1 long-lived runToolLoop; all new user msg>new rn_id; resume reuses interrupted 
rn's rn_id
RL1 new msg>pf writes in 1 txn[msg+idem rec+rn queued]; worker picks up;%exec calls eng official 
entry
RL1a appendUserTurn(store,{key,text,messageId}) idem pre-writes user turn&%persist settles 
dangling tool_use at ledger tail
RL1b (E/src/store/append-user-turn.js:262)
RL2 resume=true&store&orig runId>restores transcript|run-state|run-snap|pending tc
RL2a host executeTool+idempotent@tool-id; loop ! gt(claim) external 
exactly-once(E/README_cn.md:442)
RL3 partialPersistence&also stream:true; meaning=persist dying text@resume reuse, ! retry policy
RL3a (E/src/loop/orchestrator.js:958-960)
RL4 store impl@pf&lands@pf db; sole copy !! left@worker-local
RL5 worker lease expired>pf reaper runs resume w/ same rn_id+store; restore tc ledger first>engine
EN2 API=POST Vkeys(plaintext echoed 1x)|DEL Vkeys/{id}(revoke&end its ss)|POST|GET Vagents|POST 
S|POST S/{id}/messages|GET S/{id}|GET S/{id}/events(SSE,seq cur)|POST S/{id}/resume|POST 
S/{id}/abort|POST S/{id}/approvals/{aid}|GET|POST Vmcp(DF1)|GET Vcx/ws|POST Vcx/claim|POST 
Vcx/complete|POST Vcx/ frames
RL6 admin(Vkeys,Vagents)=login cookie+CSRF; AA=Bearer k; ss owner !! overridden@req body
RL7 k scope=agent:read,agent:write,session:create,session:read,message:write,session:resume,
RL7a session:abort,approval:write; all ep also checks ss owner&resource state
RL8 all POST+carry Idempotency-Key; scope=(owner,method,route-template,key); pf persists payload 
hash+status+resp body
RL8a same key+same payload>replay orig resp; diff payload=409 idempotency_conflict
RL8b replay create-ss+return orig ss_id/rn_id, !! enqueue task again; msg-append key==stable 
messageId
RL9 err=invalid_request,unauthorized,scope_denied,not_found,conflict,idempotency_conflict,
RL9a lease_expired,quota_exceeded,rate_limited,internal_error; details ! secret&! authzd tool args
RL9b transport failure !! return empty success-shape 
res(F/apps/mcp-dispatch/src/httpClient.js:10-17)
RL10 SSE all event carries ss-monotonic seq; write session_events first>send; id=event 
id;reconnect@Last-Event-ID|?after=
RL10a stale cursor>send stream.reset+current snap ref; event names==pf stable contract,
RL10b projection=onDelta(text.delta),onEvent 
round_start,onRound/round_end,onToolCall+tool_use(tool.call),
RL10c onUsage(usage),cx 
progress/result,state-change(run.state),final(run.completed|failed|aborted)
RL11 stream 3 hard rules: all frame flushed at once; upstream read style "return on response 
headers" style, !! buffer whole;
RL11a pf sends comment lines as hb, period derived<- meas: shortest idle timeout(!! hardcode 
const)
RL11b fate>browser close+chosen: propagate abort(saves quota)|keep@re-read;default leak==burned 
quota
RL12 all state change: commit db&event ledger first,>SSE
RL13 offline semantics(all cell+answer) SSE drop ! cancel rn; worker lost>reaper resume same 
rn_id; cx drop>! infer tc un-executed
RL13a late cx res>revoke|abort>rejected@stale epoch
ST1 queued>running(worker claim)|aborted|failed(unrecov input)
ST2 running>waiting_tool|waiting_approval|paused(recoverable fault)|completed|failed|aborted
ST3 waiting_tool>running(res recond)|waiting_approval|paused(lease expired&res 
?known)|failed|aborted
ST4 waiting_approval>running(authzd reviewer approves)|failed(rejected)|aborted|paused(wait over 
limit)
ST5 paused>queued(authzd principal resumes)|aborted; holds no worker&tc lease
ST6 completed|failed|aborted==rn terminal; new user msg appended>queued(new rn)
PF1 hello C>S(connector_id,manifest_version)|grant S>C(identity,authz scope,manifest recon res)
PF2 toolManifest C>S(full tool_id,description,inputSchema,rw-level,manifest_version,hash)
PF3 claim both-ways(mode=new|recon>call_id,tool_id,input,lease_until,epoch)|progress 
C>S(call_id,epoch,progress_seq,stage code,non-sensitive summary)|result 
C>S(call_id,epoch,success|error,bytes,chars,summary)
PF4 renewLease C>S(call_id,epoch)|ping both-ways(nonce,last acked frame_id)|page both-ways(big res 
paging)
RL14 all frames carry frame_id,protocol_version,connection_id; authn only@app handshake header|cx 
cred;authn&disp separated, disp frames also carry stable call_id&epoch
RL15 carrier=WS primary+lp fallback(Vcx/claim,Vcx/complete,Vcx/frames) sharing one 
frame/ID/state/fencing/err semantics
RL15a claim wait timeout==no work yet, ! failure; WS only lowers latency
RL16 hb H<<shortest idle timeout T_idle on path & H<lease ttl L; T_idle+meas;disconnect log+print 
connection_id,last-frame time,drop time,gap since last frame
RL17 300s&120s=only eng CLI's MCP carrier limits(HTTP/stdio), ! WS liveness, !! use as lease ttl;
RL17a 4096 belongs to same limit(E/bin/mcp.js:10-12; E/docs/mcp-design.md:55-61)
RL18 tc ledger: 1 row per logical tools/call, uk(rn_id,engine_tool_id); state 
pending>issued(lease_until)>completed|expired|failed; all claim/renew bumps epoch&returns fencing 
token
RL19 expiry>record expired first;<reconnect recon proves un-executed & same 
tool_idem-retryable>@txn set back pending&bump epoch
RL19a else rn stays paused; !! copy logical tc row@retry
RL20 reconnect fixed ordr hello>grant>toolManifest>grant>claim(mode=recon)>recond>normal claim;
RL20a manifest re-sent full all time(!! skip@unchanged hash); removed tools !! new claim,issued 
leases validated to end@their original snap
RL20b local exec state ?known>pause, !! fake empty queue
RL21 res>4096 chars: result frame first carries result_id,char-count,UTF-8 byte-count,sha256,first 
cursor,
RL21a receiver pages@opaque cursor, splits on Unicode char boundary,<=4096 chars/page;booked once 
fully received&hash checked
RL21b pages !complete>!! hand fragment to model; cx+persist spool until final ack
RL22 model-visible tool set==ag wl&MCP tools/list&session_grant; intersect, arg schema, grant 
checked all@pf svc; !authz tool !! enter eng tools def; !! rely on model self-restraint
RL22b cx native tools if ! MCP, their manifest==equivalent capab snap@tools/list
RL23 cx re-checks%exec: canonical path@allowlist; read/write/delete authzd separately(default 
read-only); shell&arbitrary cmd off@default; re-check arg type/len/path/manifest 
version;connector_id,epoch,tool_id+match
RL24 direction !! flip: real file&shell power@user env; user+treat pf as untrusted caller;
RL24a pf svc-side trim ! replace cx local final authz; policy only@pf>hostile|buggy pf still asks 
any local capab
RL34 MCP only at cross-trust-boundary(user custom tools@pf; pf exposes ag to external 
agent);engine>exec 1 hop ! via MCP
RL34a eng MCP==single-proxy tool design, +1~2 RT per use, small tool surface==pure 
loss(E/docs/mcp-design.md:5-11)
RL35 pi==probe ! tenant; risk stated: pi starts pf ss>its cx dials back to same machine&same 
paths==nested exec@one trust domain, budget&allowlist counted as 2 indep consumers
EN3 
tables=users,api_keys,agents,agent_versions,connectors,tool_manifests,sessions,runs,s
ession_messages,transcript_entries,tool_calls,tool_call_pages,session_events,approvals,i
dempotency_records,audit_records
RL25 all pk=VARCHAR(32) string; newId(prefix)=prefix+newID(16) ~20 chars; 31-char set(no 
0o1il);same as global AGENTS section 3.4
RL25a ts encoded@base(!! char-substitution obfusc, ! order-preserving); strictly 
incr==lexic==creation ordr; bucket@random-part length; clock rewind reuses last ts
RL25b time fields written@app@UTC; DDL !! DEFAULT CURRENT_TIMESTAMP
RL25c impl passes 3 asserts: same ms>=5000 strictly incr / mixed random-part lengths all incr / 
still incr>clock rewind
RL26 id prefixes usr,key,agt,av,con,tmf,ses,run,msg,trn,tcl,tcp,evt,apr,idem,aud;%impl register@
RL26a pf/docs/design/data-model.md(file !built, built+slice 1)
RL27 uk&idx api_keys(hash); tool_manifests(connector_id,version); runs(session_id,seq) 
uk+(state,lease_until) lease scan; session_messages(session_id,seq);
RL27b transcript_entries(session_id,seq)+(rn_id,seq); tool_calls(rn_id,engine_tool_id) 
uk+(connector_id,state,lease_until) work-pickup scan;
RL27c tool_call_pages(call_id,page_no); session_events(ss_id,seq) as SSE 
cursor;idempotency_records(owner,route,key); aud indexed@owner_id,created_at,ss_id
RL28 db product ?; table design db-neutral; event&run seq==in-session ordinal, ! pk
RL29 k stored only as svc-side HMAC-SHA256 hash+unsec key_id; plaintext echoed once at 
create;constant-time compare; svc pepper rotation supported
RL30 revoke prop 5 steps(1) txn mark revoked+aud(2) find non-terminal ss bound to k, write 
abort_requested&bump fence
RL30a (3) wake worker; worker checks k state%all round&all disp&triggers abort(4) cx 
renewLease/result checks fence&k state, stale epoch rejected
RL30b (5) open SSE receives run.aborted>closes; lost worker ended@reaper, !! revive revoked 
rn@reconnect
RL31 3 budgets indep token(per rn input/output/total, summed<- eng usage events)|
RL31a count(k api req count, ss rn count, rn tc count)|bytes(api req body, cx in/out, SSE 
events,cumulative res storage)
RL31b exhausted>paused|failed as ag def decides; !! silently trim>report full success
RL32 aud fields=actor_id,api_key_id,on-behalf-(owner/ss owner),action,ag_id,ss_id,rn_id,tool_id,
RL32a connector_id,req&res bytes,truncated?,duration,outcome,err code,request_id,IP,created_at;
RL32b sensitive body stored only as managed ref|hash
LY7 pf=Node resident svc(eng declares node>=22(E/package.json:6-7)); front rproxy owns 
TLS/route/rate-limit/upgrade/SSE
LY7a all durable state@db>proxy needs no sticky session
LY7b WS path allow upgrade+keep 2-way frames+off conn buffering; SSE path off response 
buffering+pass event-stream+read timeout>hb interval;
LY7c lp allow long requests&upstream timeout>1 claim wait window; all timeout values 
derived<-deploy meas, this doc invents no constant
LY8 cx !! require Node@user env; contra=asb prod=IIS in-process&no 
Node(A/docs/iis-deploy.md:10)>wire protocol+language-neutral; Windows-side cx=standalone.NET 
Worker Service, !! bind life-cycle@IIS app pool
LY9 cn join shape(==landing pos) browser uses same-origin cookie to its own bend(same-origin 
EventSource works, no custom header needed)
LY9a cnb holds k as per-frame stream proxy+cancel prop+keeps "cn user<->pf ss" map;cnb !=cx(it ! 
exec tools)
LY9b verif fact asb ARR/URL Rewrite rproxy plan abandoned, no proxy 
layer@path(A/docs/iis-deploy.md:4; A/docs/ops.md:205)
LY9c whole repo has zero stream ep today(only hit MemoryStream)>SSE=new capab@it
LY9d /api/employees read has admin gate(A/dotnet/src/Asb.Api/WriteEndpoints.cs:208-211)
LY9e meas /api/strategy=44942B ~13k token(11 categories/19 projects/27 milestones/18 action/14 
employees)>page context can be uploaded<- payload fend already loaded
FL1 browser(cookie)>cnb>pf AA(POST start ss/GET events)>worker>eng runToolLoop>executeTool>tc 
ledger>cx gateway>cx local allowlist>local capab(fs read|write|local MCP server)
FL2 event stream eng observe hooks>session_events(write first)>SSE>cnb frame relay>browser
FL3 cx face dial-out WS|lp; big res via page; res booked>engine next round
FL4 cross-cutting key revoke>worker per-round check+gateway rejects stale epoch; reaper>same rn_id 
resume; appr>waiting_approval
GT3 t/api-sessions assert valid scope can create ss; no scope=403; same idem key same resp; diff 
payload=409
GT4 t/session-run-resume fake provider runs 2 rounds; kill worker>resume same rn_id; same 
messageId appears only once@ledger
GT5 t/connector-long-poll 2 claims !! get same live lease; complete+stale epoch expired lease 
rejected
GT6 t/tool-manifest-pages svc takes 3-way intersection; 4097-char res paged>sha256 
matches;over-authz tool rejected%exec
GT7 t/connector-ws net-cut reconnect recon orig call%new work; same call_id&same final as lp
GT8 asb dotnet test dotnet/tests/Asb.Tests/Asb.Tests.csproj --filter 
FullyQualifiedName~AgentStreamProxy
GT8a assert includes GT1,&k never appears@browser response|page script; this=Asb.Api first stream 
ep
GT1 stream gate(generic) first text.delta ts clearly earlier than rn final; unplug 
client>reconnect@Last-Event-ID, missing frames all refilled&seq no holes(else==no stream)
GT9 join-cost gate*(pending approval) asb-side change=1 fend chat cmp+1 bend stream proxy 
ep,+tests<=400 lines
GT10 defer(probe) t/agent-mcp-probe tools/list exposes only authzd ag; tools/call returns 
ss_id&final retrievable<- same AA; probe-created ss carries probe marker@aud
DF1 pf as MCP server(Vmcp) out MVP; trigger=some other-owner system+call pf ag as tool
DF2 multi-tenant out MVP; trigger=first non-self-owner k producing>=1 production ss; same-owner 
local probe ! counted;>met re-evaluate isolation promise+add cross-user ss/cx/k 3 authz-breach 
tests
DF3 cx in v1?(see OQ2); if@v1>GT5,GT7&RL20,RL21 tests move+it
DF4 human approval workflow; trigger=first real tc hitting an approval policy aud record
DF5 auto retry policy; trigger=fault injection proves specific fault causes recoverable loss, 
scope set@no-repeated-side-effect asserts
DF6 multi-region&horizontal sharding; trigger=load test proves single db|queue at approved 
capacity/ latency thres
DF7 tool market&cross-user sharing; trigger=2 indep owners explicitly want to share 1 
tool&identity authz review done
DF8 cn-face WS mux; trigger=meas active-ss x 1 upstream conn per ss approaching IIS/app 
connection|thread limit
OQ1 identity on-behalf method(blocks finalizing API authn section covering RL6..RL11)
OQ1a A=signed header(X-Act-As-User+HMAC)&pf explicitly grants owner on-behalf ability&writes aud
OQ1b B=cnb swaps ms per ss(bound to user); B isolates cleaner, cost=+1 RT+1 ticket 
table;un-chosen>aud "on whose behalf" lies&admin gate undecidable; deciders=pf owner+asb owner
OQ2 cx&MCP boundary@v1? per position suggestion ship v1 w/o(v1 tools only inside pf==svc direct 
calls to biz API); decider=user
OQ3 to confirm k issuing duty&user mapping; transcript/aud/tc-res retention&deletion 
duty(privacy); reverse-proxy/LB/NAT shortest idle timeout+meas:@ops; Windows-side .NET cx 
install/service acct/upgrade/firewall+Windows owner confirmation
UN1 no WebSocket runs anywhere on this box today(twk no ws dep, eng no impl); WS coverage ?
UN2 GT9 400 lines=my proposed number, unapproved; ?>"easily" always true
UN3 budget numbers, appr roles, db product, hb&lease constants all ?, not written as fact
UN4 all cited line numbers=261121 dev-box disk state; impl start re-verif against current disk
!CHK excl-this-line lines=265 bytes=18265 sha8=d6f2e23f ids=95 asserts=151 tokens=5239
