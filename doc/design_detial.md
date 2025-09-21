# 1) AI-Facing Brief (What to Build & Why)

**Goal:** Visualize a multi-agent orchestration (1 master agent + N sub-agents，每个 agent 下都有各自的 Tool) that works on uploaded PCAPs and a user-stated network problem. The UI must:

* Make users *feel* the system is actively working (parallel/serial steps, live progress, partial results).
* Show **which agent** is doing **what**, with **which tools**, current **status**, and **outputs** at each step.
* Allow users to **inspect** and **drill down** into each step’s artifacts (tables, charts, snippets, queries) without leaving the main thread.
* Support **dynamic plans**: master agent may spawn, reorder, parallelize, or skip steps based on findings. 这个过程是动态的，每个步骤不是预先生成好的，而是会动态一个一个加载出来
* Provide **reproducibility**: each step retains inputs, tool invocations, parameters, and outputs.
* **Scope constraint:** Only PCAP-derived data and protocol decoders. No host/system logs, no resource metrics.

**Primary scenario to optimize for:** User reports “DNS service access is slow.” PCAP shows DNS resolution is normal; the true root cause is downstream application response latency.

---

# 2) 具体设计：Timeline + DAG (Chat‑Adjacent DAG Runner)
Goal: 面向终端用户，默认简洁，技术细节按需展开。
初始阶段：上传文件
-上传文件完成后，后续的页面都是对话页面，始终有一个输入框在最下面

第一阶段：还没开启分析运行仅完成了文件上传
-正文居中，显示文本：1 service has found. 下面显示一个拓扑图：client - 网络设备 - 捕获点 A - 网络设备 - server（捕获点 A 就是我们上传的包）
-紧接着下面出现一个表示 holding 的小动画 icon，配上等待用户输入的提示语：请告诉我你想要怎么分析

第二阶段：用户输入想要分析的问题
此时用户在输入框中输入想要分析的问题
此时变成 Two‑Pane Layout
-左侧：Conversation & Live Run Card
  -顶部固定一个大标题，大标题是用户输入的问题。副标题是用户上传的文件
  -下面正文首先是一段描述理解用户要做什么事情的简短描述
  -再下面是一张 Live Run Card（进行中）：总体进度条、状态徽标（ running/completed ），以及任务耗时。会动态更新当前 DAG 内部已经完成到哪一个步骤
  - 运行完成后，Live Run Card 收起为一张 Result Card，并且关闭右侧 DAG ，回到只有 one pane layout（点击card 可以再次在右侧打开 DAG 图）。

-右侧：DAG Runner（自动向下执行）
  -DAG 不是一个事先就已经画出来的完整图，而是动态的从上到下动态逐渐加载出来当前正在做到哪一步；需要自动高亮当前正在执行节点并在完成后平滑滚动并画出下一个节点。每个节点之间使用连线连接起来
  -节点有 agent 节点和 Tool 节点，并且设计上有区分。每个agent 都有自己的 Tool。子 agent 的 Tool 调用完成，这个子 agent 才算做完。
  -每个节点仅显示：通俗标题 + 状态徽标 + 1 条微洞察
  -每个 Tool 点击右侧才会划出来一个抽屉，有详细展示：overview（展示结果数据），Advanced（展示具体的入参回参），默认Advanced折叠起来
  -并行节点并排显示

第三阶段：完成分析输出总结
- 此时第一阶段拓扑图和第二阶段的Live Run Card都收起来，变成一个总结卡片，总结其中完成的事情、走了多少步骤、查了多少数据、调用了多少工具，有一个汇总。并且这个 card 点击之后还能在正文展开，展开就是第二步的内容
- 正文输出最终的总结分析内容。内容需要有文字和 chart 和 数据流明细表格（类似于 wirshark 的流明细）组成


Minimal Defaults for End Users
-所有状态提供文本+图标；Skeleton 用于规划/加载阶段。

# 3) 示例数据，基于这个数据构建页面

### Step 1 — Capture sanity & mix (serial)

* **Node ID**: `S1`
* **Agent**: Capture Overview Agent
* **Tools (in order)**

  1. `pcap.inspect({ file: "slow-dns-case.pcap" })`
  2. `pcap.window()` → `{start:"10:00:00", end:"10:10:00", duration:"10m"}`
  3. `pcap.protoMix()` → `{DNS:3.1%, TCP:84.7%, QUIC:0.0%, Others:12.2%}`
  4. `pcap.lossCheck()` → `captureLossFlags:false`
* **Status**: `completed` (1.9s)
* **Micro-insight**: *10-min capture, TCP-heavy; no capture loss flags.*
* **Overview Artifacts**

  * Table: Protocol mix
  * Text: Time window summary
* **Advanced**

  * Inputs, decoder version, PCAP SHA256, packet/byte counts

---

### Step 2 — Build flow table (serial)

* **Node ID**: `S2`
* **Agent**: Flow Table Agent
* **Tools**

  1. `flows.build({ fiveTuple:true, directions:"bi" })`
  2. `flows.index5Tuple()`
  3. `flows.tagDns()`
* **Status**: `completed` (3.8s)
* **Micro-insight**: *45,213 flows total; DNS responses: 2,134.*
* **Overview Artifacts**

  * Table: flow counts by L4 proto
* **Advanced**

  * Params, flow index footprint, memory stats

---

### Branch A (parallel) — DNS correctness & RTT

* **Node ID**: `A1`
* **Agent**: DNS Agent
* **Tools**

  1. `dns.decode()`
  2. `dns.rttStats({ percentile:[50,95,99] })` → `p50:18ms, p95:35ms, p99:49ms`
  3. `dns.validity()` → `SERVFAIL:0.0%, NXDOMAIN:0.0%`
  4. `dns.answerStability({ window:"10m" })` → `stable:true`
* **Status**: `completed` (2.4s)
* **Micro-insight**: *DNS fast and clean (p95≈35 ms), no SERVFAIL/NXDOMAIN.*
* **Overview Artifacts**

  * Chart: DNS RTT CDF
  * Table: response codes distribution
* **Advanced**

  * Query count, timeouts, retransmits, decode stats

---

### Branch B (parallel) — Link DNS answers → service flows

* **Node ID**: `B1`
* **Agent**: Service Correlator Agent
* **Tools**

  1. `dns.joinAaaaToFlows({ target:"200.0.50.3" })`
  2. `tls.sniExtract()` → detects `api.example.com` on `{203.0.113.10:443}`
  3. `cohort.make({ name:"service-cohort", filter:"dst=203.0.113.10:443" })`
* **Status**: `completed` (2.1s)
* **Micro-insight**: *DNS resolves to service cohort {203.0.113.10:443}, SNI=api.example.com.*
* **Overview Artifacts**

  * Snippet: A/AAAA mapping → `{200.0.50.3 → 203.0.113.10}`
  * Table: service-cohort flow count, time range
* **Advanced**

  * Join cardinality, unmatched lookups, SNI extraction rate

---

### Step B→B1 (serial after B) — TCP latency profiling on service flows

* **Node ID**: `B2`
* **Agent**: TCP Latency Agent
* **Tools**

  1. `tcp.handshakeRtt({ cohort:"service-cohort" })` → `median:22ms, p95:41ms`
  2. `tcp.retxStats({ cohort:"service-cohort" })` → `retxRate:0.3% (low)`
  3. `tcp.appGapDetect({ gapAfter:"server-ACK→first-app-payload" })` → `median:720ms, p95:1.8s`
  4. `tcp.waterfall({ sample:50, align:"SYN" })` → per-flow timing waterfalls
* **Status**: `completed` (6.7s)
* **Micro-insight**: *Network OK; large app think-time after establish (median \~720 ms).*
* **Overview Artifacts**

  * Chart: App-gap distribution (histogram)
  * Chart: Handshake RTT boxplot
  * Gallery: 5 sample waterfalls
* **Advanced**

  * Per-flow stats (CSV), detection thresholds, sampling notes

---

### Join — Evidence diff: DNS vs service timing

* **Node ID**: `J1`
* **Agent**: Evidence Diff Agent
* **Tools**

  1. `cohort.sideBySide({ cohorts:["dns","service-cohort"], metrics:["rtt","appGap"] })`
  2. `cohort.diffTiming({ focus:"end-user wait budget" })`
* **Status**: `completed` (1.6s)
* **Micro-insight**: *Wait time dominated by app response; DNS + network contribute minimally.*
* **Overview Artifacts**

  * Chart: Stacked wait-budget (DNS vs handshake vs app-gap)
  * Table: p50/p95 per component
* **Advanced**

  * Cohort definitions, sample sizes, confidence intervals

---

### Final — Narrative summarizer

* **Node ID**: `F1`
* **Agent**: Narrative Agent
* **Tools**

  1. `writer.composeSummary({ style:"operator-brief" })`
  2. `writer.makeCharts({ include:["waitBudget","appGapCDF","topFlows"] })`
* **Status**: `completed` (1.2s)
* **Micro-insight**: *DNS healthy; perceived slowness from server-side latency post-TLS.*
* **Overview Artifacts**

  * Text summary (see Phase 3 below)
  * Charts embedded
* **Advanced**

  * Prompt seed, outline, rendering timings