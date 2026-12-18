---
layout: post
title: "全双工才是下一跳：从 ChatGPT Skydive 看 vLLM-Omni 统一会话框架"
date: 2026-12-17 12:00:00 +08:00
categories: [工程篇]
tags: [LLM, AI-Infra, 多模态, vLLM-Omni, Realtime]
mathjax: true
description: "上周 Skydive、昇腾大会和 vLLM 全双工博文碰巧叠在一起。这篇用比较平和的第一人称，把会话框架，以及打断校准、任务作废和视觉流增量 Prefill 这三件生产里的事写清楚。"
---

上周这几件事叠在一起，我自己也觉得巧。12 号我在昇腾软件开源大会上讲了 [Realtime Omni 的生产实践](https://github.com/InferMatrixLab/infermatrix-marketing/blob/main/vllm_omni/slides/20261212%20%E6%98%87%E8%85%BE%E8%BD%AF%E4%BB%B6%E5%BC%80%E6%BA%90%E5%A4%A7%E4%BC%9A/01%20%E9%AB%98%E6%80%A7%E8%83%BD%20Realtime%20Omni%20Serving%EF%BC%9A%E7%94%9F%E4%BA%A7%E5%AE%9E%E8%B7%B5_%E6%9C%80%E7%BB%88%E7%A8%BF.pptx)。我想说的其实很简单：全双工首先不是「模型会不会抢话」，而是会话要先成为一等公民。14 号 OpenAI 发了 [ChatGPT Skydive](https://openai.com/index/meet-skydive/)：对着 Mac 说话，模型看着你的屏幕直播，可以在你还没说完时就开始操作；你改口，它跟着改方向。15 号，我参与写的 vLLM 博文 [Full-Duplex Conversations with vLLM-Omni](https://vllm.ai/blog/vllm-omni-unified-duplex) 也合进了主站（[PR #363](https://github.com/vllm-project/vllm-project.github.io/pull/363)）。

最近大家在聊「AI 会用电脑了」。从 serving 的角度看，我更关心的是交互的时钟变了。开源这边，这件事的底座不是再包一层 Chat Completions，而是 [RFC #7181](https://github.com/vllm-project/vllm-omni/issues/7181) 那条以会话为唯一权威的全双工框架，也是我大会稿的骨架。

博文里已经写过 quickstart 和逐模型细节。这篇顺着同一套栈，只展开三块：

```
① 统一全双工框架到底统一了什么（RFC #7181）
② Native Duplex 和 Turn-based + VAD 为什么能共用同一条会话
③ 接入业务后真正难的三件事：打断后的历史校准、可作废的异步任务、视觉流增量 Prefill
```

MiniCPM 的数字是博文里的 H100 Seed-TTS 夜测；Qwen3-Omni 的 Chat Serving 消融和视频流 Prefill 是我大会稿里的。不把闭源产品的内部实现安到开源栈上。

## Skydive 换的是时钟，不是鼠标 API

Computer Use 的旧环是半双工：看一眼屏幕、动一下、再看一眼。OSWorld 2.1 上，同一套 GPT‑6.1 Terra，旧路径大约 11 分钟做完一项桌面任务，Skydive 大约 2 分钟。官方给的原因也很工程：推理栈改成实时推音频和图像，连接层按实时控制重做，桌面变成 live video feed，说话时语音直接进模型。

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/clock-loop.svg" alt="左边截图推理环大约十一分钟，右边持续视频和音频同一条会话大约两分钟" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 1. 换的是时钟。左边你说话时模型在等这一轮结束；右边输入能进正在进行的计算。</em></p>

从 serving 角度看，这四件事必须同时成立：

| 产品现象 | 对 serving 的要求 |
| --- | --- |
| 你还在说，它已经开始点 | 输入能进入**正在进行**的计算，而不是等这一轮 `response.done` |
| 屏幕一直在变 | 视觉是流，不是每轮一张图；KV 必须增量，不能每帧重 prefill |
| 你改口，它改方向 | 打断之后，已播内容、未完成工具、旧查询结果都要有归属 |
| 它在屏幕上画圈解释 | 输出不只有 PCM。文本、标注、工具调用和语音共享同一条 session |

Chat Completions 做不到这些，不是因为 `stream: true` 不够快。`POST /v1/chat/completions` 把一次回复的输入钉死。纠正可以再发一个请求，但两条请求不共享播放进度、不共享进行中的 `call_id`、也不共享还在滑的视觉窗口。并行请求还不是会话：两条线可以同时响，但不共享正在进行的那次谈话。

全双工先解决的是：**一条长寿命 session，两边同时开着。** 模型会不会自己决定 LISTEN / SPEAK，是这条 session 上的执行模式，不是另起一套服务。

## 生产里的全双工，比 Demo 多三件事

博文里我们用摄像头纠正当主线：助手在讲飞机，你说「我指的是左边那只鸟」。这个例子把三种时钟讲得很清楚。大会上我换了一个更接近生产的场景——一次预约改期。客厅里电视开着，用户对着手机说「好」的时候，其实不太容易分清：他是在应助手、应家人，还是电视里刚好接了一句。

三种并发叠在同一条会话里：

1. **指令归属。** 那声「好」是用户说的，还是环境声？如果是用户，是在答助手，还是在应家人？涉及改约，还要拿到他对具体日期的确认。
2. **话轮控制。** 「我想改到……」停了一下。助手复述时，用户又说「不对，是周六」。句中停顿要不要接话？已经播出去的「周五」怎么写进下一轮历史？
3. **迟到结果。** 后台还在查周五余位，人已经改口要周六。查询 A 的结果回来时，还能播吗？HTTP 请求并不知道会话已经换代。

Demo 往往只需要 barge-in。生产里还要问：谁在说、说到哪了、后台那件事还算不算数。这三件事都要求 **会话是一等公民**：epoch、turn、playback ledger、tool call 生命周期，必须有一个唯一所有者。

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/interaction-modes.svg" alt="同一句纠正分别走 Chat Completions、Turn-based Duplex 和 Native Duplex 三条时钟" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 2. 同一句纠正，三种时钟。Chat Completions 把纠正做成第二次请求；Turn-based 在同一条 session 里切一轮；Native 让新输入改正在进行的计算。</em></p>

## 统一框架到底统一了什么

早期 duplex 的问题，[RFC #7181](https://github.com/vllm-project/vllm-omni/issues/7181) 写得很清楚，我自己也遇到过：会话状态机在 serving 和 engine 里各有一份；`AsyncOmni` 被 duplex 字段撑胖；`/v1/duplex` 和 `/v1/realtime?duplex=1` 重叠；模型插件还要同时维护 engine extension 和 serving adapter。结果是改一次打断，要在 WebSocket handler、RPC 边界、Orchestrator 三条路径上同时对齐。漏一处，现场就很难查。

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/unify-before-after.svg" alt="统一前 serving 和 engine 各持一份会话状态机，统一后 handler 只做传输会话只活在 runner 上" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 3. 统一之前两套账，统一之后一层权威。会话只能有一个主人。</em></p>

统一之后的规则只有几条，但决定了后面所有模型接入的成本：

```
① 一个会话权威。
   DuplexEngineSession 只被 DuplexSessionRunner 持有，活在 orchestrator 循环上。
   上面只保留 handle（session id、event queue、capabilities）。
② 类型化契约。
   进会话是 DuplexCommand，出会话是 DuplexEvent。
   Realtime JSON 由编解码推导，handler 和 InlineDuplexClient 走同一套转换。
③ 按轮栈零 duplex 词汇。
   Omni / AsyncOmni / Orchestrator 不再出现 duplex 字段。
   部署用 session_mode: duplex | turn 选栈，而不是运行时用 query 切换引擎。
④ serving 只做传输。
   handler 负责 socket、信封校验、attachment / resume / replay。
   它不持有会话状态。
```

对外入口收成 `WS /v1/realtime?duplex=1`（`/v1/duplex` 是别名），外加有能力时的 `POST /v1/chat/completions`。Chat 路由走同一套阶段权重，但没有 session——它是这条引擎上的按轮生成，不是 duplex 的降级开关。

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/session-stack.svg" alt="传输层、会话权威、模型插件和 Thinker/Talker/Code2Wav 阶段分层" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 4. 一层会话权威，两种执行模式。Native 的 LISTEN/SPEAK 和 Turn-based 的 VAD commit，都是 DuplexModelPlugin 的差异，不是两套服务。</em></p>

这张图里我最在意的分层是：**接口、交互模式、模型执行，是三层，不是一层。** 很多人把「全双工」理解成「模型边听边说」。那只是最上面那一层里的一种执行。框架真正要保住的是中间那一层：无论模型自己会不会让步，客户端都可以在助手还在出声时继续推麦克风和摄像头。

| 层 | 负责什么 | 不负责什么 |
| --- | --- | --- |
| 传输 | WebSocket、Realtime 编解码、resume token、replay | 话轮、KV、播放历史 |
| 会话运行时 | 准入、mailbox 顺序、epoch fence、VAD、playback、history、tool 匹配 | 具体 LISTEN/SPEAK 语义 |
| 模型插件 | 能力声明、输入打包、LISTEN/SPEAK 或按轮 commit、保留哪些状态 | socket 与租约 |
| 阶段引擎 | Thinker / Talker / Code2Wav 或单阶段音频头 | 会话账本 |

Runner 的并发模型也值得单独记一笔。会话状态没有锁，因为只有 orchestrator 循环上的一个 writer。慢活（解码、重采样、VAD、`plugin.plan_append`）不在 mailbox 里同步等待，而是丢到 manager 的线程池，提交前再核对 `(epoch, turn_id)`。破坏性 cancel 默认推进 epoch，旧阶段请求绑在旧 fence 上，abort 覆盖。MiniCPM 的 native 打断是例外：Thinker 请求保留，用控制单元和 model-turn 过滤隔离已取消输出——这是为了让「改口」不必把整段 KV 推倒重来。如果每次纠正都重算一遍上下文，实时协作的延迟会很快被吃掉。

## 两种执行，共用四本账

v0.34 起，同一条 duplex session 可以跑：

- **Native：** MiniCPM-o 4.5、Haru、Nemotron VoiceChat、PersonaPlex。新音频/视频在生成过程中进入模型；MiniCPM 用 `LISTEN` / `SPEAK`，Haru 按约 133 ms 一帧产出语音或静音。
- **Turn-based：** Qwen3-Omni、AURA v2、JoyAI。每一轮回复从已 commit 的输入和保留历史构建。Server VAD（Silero + 静音策略）切话轮；Semantic VAD（Smart Turn v3.2）在候选停顿上判断是不是说完了。

两者不是「真全双工 / 假全双工」。差别只在：**新输入改的是当前计算，还是下一轮请求。** Skydive 那种「你还在说，它已经开始动」更靠近 native；客服、改期、按轮工具调用，Turn-based + VAD 往往更可控。生产上我更倾向于：**会话层必须是 duplex，执行模式按模型选。** 不必为了「更像真人」把所有业务都绑到 native 上。native 把话轮策略交给了模型，模型一旦在句中停顿处接话，应用这边几乎没有可观测的闸门。

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/four-ledgers.svg" alt="input response playback history 四本账" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 5. 四本账。ack 没到，历史就不能当成用户已经听过。这更像正确性条件，而不只是一项优化。</em></p>

四本账是两种执行都要付的：

```
input ledger     麦克风、摄像头、文本碎片按时钟入账
response ledger  当前回复的身份、是否仍在生成、和哪次输入绑定
playback ledger  客户端真正听到了多少。ack 没到，历史就不能当用户听过
history ledger   下一轮 prompt 看见什么。打断、截断、工具结果都写这里
```

另加 lease（idle TTL、断线宽限、resume generation）和 `DuplexFence(session_id, epoch, turn_id)`。请求过期按 epoch，会话身份按 session id。这是 RFC 刻意丢掉 incarnation 计数器之后的简化：id 由服务端分配，引擎生命周期内不复用；不知道的 id 就是 `unknown_session`。

VAD 也要放对层。Server VAD 判断的是声学活动，不是「这句话是不是说完了」，更不是「这句话是不是在对助手说」。Semantic VAD 只是在静音候选点上多一个完句分类器，未完就继续缓冲。当前 runtime 里两者都要求 `interrupt_response=true`；native 自动应答会话直接拒绝 `semantic_vad`。这个限制是合理的：native 模型自己在采样 LISTEN/SPEAK，再叠一个服务端完句分类器，两套话轮策略容易互相干扰。

## 生产题一：打断之后，校准的是已播历史

cancel 并不难。难的是下一轮 prompt 里，助手到底「说过」什么。

浏览器里已经排队了几秒音频。模型让步或服务端 cancel 之后，用户耳朵里听到的，和 GPU 上停住的 token，通常对不齐。MiniCPM 的 `response.listen` 只更新 listening 状态，**不清播放队列**——这句是我在博文 PR 里补上的。停播是客户端动作。如果服务侧把「模型沉默」当成「用户没听到」，下一轮就会用一段用户根本没听见的助手文本当上下文。两边记住的对话会慢慢分开。

Turn-based 路径更依赖这条回执。Qwen 的 web 客户端在 `input_audio_buffer.speech_started` 时清队列，服务端 cancel 仍在生成的回复。默认 `ack_only`：完整播完才保留全文，部分播报保留空助手话轮。需要更细的前缀时，按 token 速率估算，或用外部 ASR 对齐已播片段，再按 `response_id` 回写历史。

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/interrupt-history.svg" alt="插话检测、话轮切分、playback.ack 回写、下一轮用校准历史" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 6. 打断的工程问题不在 cancel，在已播历史。playback.ack 是一等公民，不是可选项。</em></p>

这和 Skydive 的「用户输入优先于 agent 输入」是同一类不变量。产品层用停鼠标、Esc、覆盖操作来表达；serving 层必须有一条可靠的播放进度，否则模型看到的对话和用户经历的对话会分叉。两边一旦对不上，后面的工具调用就会在错误的世界状态上跑：周五的号约上了，用户其实要的是周六。

## 生产题二：后台任务必须可作废

改期这个例子里，查周五余位是后台任务。用户已经改口要周六了，周五的查询结果还是会回来——HTTP 请求并不知道会话已经换代。问题往往不是「要不要做 function call」，而是迟到的成功回执还算不算数。

```
Capture   记下任务目标和当时的视听证据，冻在 Work Item 上
Dispatch  按 call_id 路由到工具 / Agent / 另一个模型
Return    结果回到发起会话；前台决定何时播
作废      仍 Queued/Running 的 A 被取消；迟到的 A 结果丢弃
```

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/tool-revoke.svg" alt="周五查询在用户改口周六之后被按世代号丢掉" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 7. 框架挡住旧生成，应用还要挡住旧副作用。工具是带世代号的副作用，不是发了就忘。</em></p>

vLLM-Omni 已经能做「模型发起委派，结果回到原会话」。应用要自己接入工具或 Agent；需要完整的分发和交付跟踪时，再挂一层 Harness（大会稿里我用的是 Venus / 蚂蚁与清华的 Realtime Frontend + Harness 图）。框架侧更关键的不变量是：

- 输入在工具执行期间继续走。会话不能因为一次 HTTP 工具调用变成半双工。
- 结果按 call 匹配，重复和迟到的 `function_call_output` 被拒绝。
- 客户端可以 `function_call.cancel`。Qwen 把取消和超时写成后续 prompt 里的 tool message。

Skydive 如果在你改口之后还去点旧菜单，就是这条链路断了。Realtime 会话里，工具不是 fire-and-forget。epoch fence 挡住的是旧生成；应用还要挡住旧副作用。

## 生产题三：视觉流是增量 KV，不是每帧 Prefill

Skydive 把整个桌面做成 live video。如果每一帧都做一次完整视觉 prefill，实时协作的延迟预算很快会被算力吃掉。live video incremental prefill 是我在 vLLM-Omni 里做的，博文把这条路径写进去了。简单说：视频流复用的是同一会话里前后帧的重叠，而不是每来一张图就重算一遍。

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/video-prefill.svg" alt="帧预热进入 KV 块池，查询时 APC 只补未命中后缀" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 8. 帧进来时先预热，真正查询时只补未命中的尾巴。公开 A/B 里 Thinker 文本 TTFT p50 从 162.0 ms 降到 34.7 ms。</em></p>

大会稿里这组公开 A/B（2 卡、单会话、每查询 8 帧、6 轮、窗口未满）：Thinker 文本 TTFT p50 从 162.0 ms 降到 34.7 ms（APC 关闭 → APC + 预热）。窗口满时裁掉最旧一半、按新前缀再预热；KV 块按 LRU 回收无引用的块。

这和文本 prefix cache 是同一套经济学，只是时钟不同。文本 APC 复用的是跨请求公共前缀；视频流复用的是**同一会话里前后帧的重叠**。Qwen3-Omni Thinker 上，Stage 0 APC 打开后，文本请求吞吐从 19.44 提到约 34.3 req/s（2 卡、64 并发、前缀命中率 49.4%）。命中时 Thinker 只算未命中后缀，再 `materialize` 给 Talker。多阶段流水线多了一层：KV 命中不等于下游 hidden / mm 字段也齐，缺了就不能把计算跳过去——这是我在 prefix cache 后续 RFC 里比较在意的覆盖率问题。只命中一半，后面往往更难排查。

对 Skydive 这类「屏幕一直在变、动作已经发出去」的负载，没有增量视觉窗口，实时协作很快就会退回更勤的截图。

## 性能：瓶颈从单步 Decode，变成阶段交接

全双工把延迟预算从「一个 decode step」改写成「用户开口到第一包音频，且说话过程中还能吃新输入」。优化因此更多落在阶段交界上，而不是再抠一个 GEMM。

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/stage-handoff.svg" alt="Thinker 一份 Talker 和 Code2Wav 各两份副本，首包卡在最慢的阶段交接" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>图 9. CUDA Graph 仍必要，但是阶段内的事。用户听到的首包，取决于最慢的那次交接有没有被副本和异步块藏住。</em></p>

MiniCPM-o 4.5 的语音路径（博文里的 H100 Seed-TTS 夜测，与直播里的停顿解耦）：单请求平均音频 RTF 从 0.341 降到 0.065，8 并发从 1.540 降到 0.150；8 并发平均首包从 4.14 s 到 324 ms。拆开看，是几件独立的事叠起来：Thinker 音频编码器的 paged KV + CUDA Graph、Talker 一步多帧、Code2Wav 的 DiT fusion / 整 solver 图 / 跨音色组批 / Euler 步从 10 收到 5。一步多帧在低并发划算，高并发会把调度器饿住——8 帧 vs 1 帧，在另一组配对测试里，单请求 RTF −29.6%，16 并发反而 +6.0%。这种反转在 duplex 里很常见：会话是长寿命的，batch 形状会随听/说切换，很少有一条「永远更快」的 knobs。参数看起来失效时，往往是会话形状已经变了。

Qwen3-Omni-30B-A3B 的 Chat Serving 消融（英文 Seed-TTS，640 条，预热 5 次，3 卡，64 并发）更直接说明阶段副本的杠杆，这组是我大会稿里的：

| | Batch 基线 | + Graph / Async Chunk / Async Output / Stage Replicas |
| --- | --- | --- |
| 吞吐 | 2.2 req/s | 11.7 req/s（>5×） |
| 平均音频首包 TTFP | 5,884 ms | 632 ms（−89%） |
| 平均音频 RTF | 1.15 | 0.47（−59%） |

最终配置里 Talker 和 Code2Wav 各 2 个副本。Thinker 是理解瓶颈，语音阶段是流式瓶颈，两者的最优 batch 和 SLO 本来就不一样——这和 [PD 分离]({% post_url 2026-09-19-推理INFRA方法论-06-pd-epd %}) 是同一句话，只是阶段名换成了 Thinker / Talker / Code2Wav。Async Chunk 让 hidden states 和 codec token 分块交接，上下游重叠；Async Output 把 connector payload 的组装从 Decode 同步路径拿掉。Replica 解决的是「一个语音阶段拖住整条会话」。

我自己的判断：**Realtime Omni 现在更值得花时间的地方，已经从「单步 kernel」转到「阶段间的队列 + 会话级调度」。** CUDA Graph 仍然必要，但 graph 是阶段内的事；用户听到的首包，取决于最慢的那次交接有没有被副本和异步块藏住。

## 几点看法

**1. 全双工先是会话模型，其次才是模型能力。**
没有 `DuplexEngineSession`，native 模型也只能被包成一段段 Chat Completions。有了会话，Turn-based 模型也能在同一条 WebSocket 上被打断、被校准、被恢复。Skydive 展示的是会话模型的产品上限；开源现在缺的不是再一个 Realtime JSON 方言，是把会话权威收口。

**2. Native 不是 Turn-based 的完成态。**
Native 把「要不要接话」交给模型，延迟下限更低，也更难审计。客服、改期、涉及写入的工具调用，我更愿意让 Server VAD / Semantic VAD 当闸，模型只在 commit 之后说话。两种执行应该继续共存，插件缝就是为这件事留的。听起来更自然，不等于更容易上线。

**3. `playback.ack` 比 barge-in 更接近产品正确性。**
能打断只说明链路通了。下一句是否还在「周五」上纠缠，取决于已播前缀有没有写回历史。任何把 PCM 当 fire-and-forget 的 Realtime 实现，都会在第一次插话后漂。

**4. 视觉流和语音流是同一类增量问题。**
音频有 chunk period 和 codec frame；视频有帧窗口和 block hash。两者都是「只算新尾巴，保留旧 KV」。Computer Use 从截图环升级到 live feed，本质上是把视觉也当成 duplex 输入时钟，而不是 prompt 里的一张图。

**5. 工具必须带世代号。**
会话不断、请求换代。旧 `call_id` 的成功回执，默认不该再播给用户。Realtime Agent 的正确性，很多时候不取决于模型更聪明，而取决于迟到的结果进不了扬声器。

**6. 开源对齐的是交互形态，不是去复刻一个 Skydive。**
桌面控制、安全栈、overlay 渲染是产品层。开源该对齐的是：持续视听输入、会话级状态、可打断、可作废、可恢复。协议已经尽量贴 OpenAI Realtime 的事件名，并在 Tier 2/3 加了视频、playback、resume。这条路我觉得是对的：应用侧不必为每一个开源引擎再学一套私有信令。对齐交互形态就够了，不必去复刻一个闭源桌面 agent。

**7. 全双工 serving 这边已经差不多了。下一跳更像是 CUA 怎么提速。**
CUA 是 [Computer-Using Agent](https://openai.com/index/computer-using-agent/)，OpenAI 给 Operator 那套「看屏幕、点鼠标」模型起的名字。旧环是截图、推理、再截图。Skydive 把它换成 live video 和音频 token 流，同一套 GPT‑6.1 Terra 在 OSWorld 2.1 上从大约 11 分钟收到 2 分钟。会话级全双工我们这边能力已经够用了；还没做完的，是这条操控环怎么从半双工截图变成持续共享上下文。视觉增量 Prefill、阶段交接、改口后别去点旧菜单，都是给 CUA 提速，而不是再证明模型会不会抢话。

## 还没做完的四件事

大会稿我收在四条演进上，现在看法没变：

| 方向 | 缺什么 | 建议怎么验收 |
| --- | --- | --- |
| 场景感知 | 说话人、受话对象、环境声 | 背景人声误触发率 |
| 动态均衡 | 各 stage 按负载扩缩和改路由 | 单卡吞吐、延时尖刺 |
| 可控并行任务 | 对话中跟踪、改口、取消 | 旧结果误用率、提前报成功率 |
| 长会话与恢复 | 播放历史、上下文预算、重连 | 恢复率、重复播放 / 事件重放 |

博文 Next steps 里还有两条，值得单独盯：native 模型上的上下文压缩（压缩时保住 tool 结果），以及打断后的历史策略。长会话测试不该只看能否续上 WebSocket，而要看压缩之后模型还记不记得三分钟前那个充电盒上的小猪——博文里 MiniCPM Demo 考的就是这个，只是还没有收成稳定基准。续上连接之后，还得看模型记不记得那只小猪。

多说话人、多会话并发下的响应时机，才是 Realtime 的 SLO，不是 Seed-TTS 的平均 RTF。RTF < 1 只说明语音阶段跟得上播放；用户插话后 200 ms 内能不能停、停完下一句是不是用对了历史，才更接近产品能不能上线的那条线。

## 参考

- [Meet Skydive](https://openai.com/index/meet-skydive/)（OpenAI，2026-12-14）
- [Computer-Using Agent](https://openai.com/index/computer-using-agent/)（OpenAI，2025-01-23）
- [Full-Duplex Conversations with vLLM-Omni](https://vllm.ai/blog/vllm-omni-unified-duplex) · [博客 PR #363](https://github.com/vllm-project/vllm-project.github.io/pull/363)
- [RFC #7181 Unified Full-duplex Framework](https://github.com/vllm-project/vllm-omni/issues/7181) · [设计文档 fullduplex.md](https://github.com/vllm-project/vllm-omni/blob/main/docs/design/fullduplex.md) · [Realtime Duplex API](https://github.com/vllm-project/vllm-omni/blob/main/docs/serving/realtime_duplex_api.md)
- [高性能 Realtime Omni Serving：生产实践](https://github.com/InferMatrixLab/infermatrix-marketing/blob/main/vllm_omni/slides/20261212%20%E6%98%87%E8%85%BE%E8%BD%AF%E4%BB%B6%E5%BC%80%E6%BA%90%E5%A4%A7%E4%BC%9A/01%20%E9%AB%98%E6%80%A7%E8%83%BD%20Realtime%20Omni%20Serving%EF%BC%9A%E7%94%9F%E4%BA%A7%E5%AE%9E%E8%B7%B5_%E6%9C%80%E7%BB%88%E7%A8%BF.pptx)（昇腾软件开源大会，2026-12-12）
- [RFC #6494 Full-duplex serving roadmap](https://github.com/vllm-project/vllm-omni/issues/6494) · [RFC #7902 Omni prefix cache follow-ups](https://github.com/vllm-project/vllm-omni/issues/7902)
