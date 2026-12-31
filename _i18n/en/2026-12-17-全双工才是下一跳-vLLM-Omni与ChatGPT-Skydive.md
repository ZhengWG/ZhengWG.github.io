---
title: "Full duplex is the next hop: vLLM-Omni's unified session stack, read through ChatGPT Skydive"
description: "Last week Skydive, my Ascend talk, and the vLLM duplex post happened to land together. This is a calm first-person note on the session framework, plus three production problems: playback-calibrated barge-in, revocable tools, and incremental visual prefill."
card_title: "Full duplex, Skydive, and vLLM-Omni sessions"
---

These three things landed in the same week, and the coincidence still feels a little neat to me. On the 12th I talked through [Realtime Omni in production](https://github.com/InferMatrixLab/infermatrix-marketing/blob/main/vllm_omni/slides/20261212%20%E6%98%87%E8%85%BE%E8%BD%AF%E4%BB%B6%E5%BC%80%E6%BA%90%E5%A4%A7%E4%BC%9A/01%20%E9%AB%98%E6%80%A7%E8%83%BD%20Realtime%20Omni%20Serving%EF%BC%9A%E7%94%9F%E4%BA%A7%E5%AE%9E%E8%B7%B5_%E6%9C%80%E7%BB%88%E7%A8%BF.pptx) at the Ascend software open-source conference. What I wanted to say was simple: full duplex is not first about whether the model can jump in. It is about the session becoming a first-class object. On the 14th OpenAI shipped [ChatGPT Skydive](https://openai.com/index/meet-skydive/): you talk at a Mac, the model watches a live feed of your screen, and it can start acting while you are still speaking. You change direction; it follows. On the 15th, the vLLM post I co-authored, [Full-Duplex Conversations with vLLM-Omni](https://vllm.ai/blog/vllm-omni-unified-duplex), landed on the main site ([PR #363](https://github.com/vllm-project/vllm-project.github.io/pull/363)).

A lot of people are talking about “AI that can use a computer”. From the serving side, I care more that the interaction clock changed. On the open-source side, the substrate is not another Chat Completions wrapper. It is the session-first duplex stack in [RFC #7181](https://github.com/vllm-project/vllm-omni/issues/7181) — the same spine as my conference talk.

The quickstart and the per-model walkthroughs are already in the vLLM post. This note follows the same stack and stays on three points:

```
① What the unified full-duplex framework actually unified (RFC #7181)
② Why native duplex and turn-based + VAD can share one session
③ The three production problems that show up after a demo: playback-calibrated barge-in, cancellable async work, incremental visual prefill
```

The MiniCPM numbers are from the H100 Seed-TTS nightly in the post we wrote. The Qwen3-Omni chat-serving ablations and the video-stream prefill are from my slides. I am not projecting closed-source internals onto the open stack.

## Skydive changed the clock, not the mouse API

The old computer-use loop is half-duplex: look at the screen, act, look again. On OSWorld 2.1, the same GPT‑6.1 Terra family takes about 11 minutes per desktop task on the old path and about 2 minutes with Skydive. The stated reasons are engineering ones: the inference stack streams audio and images in real time, the connection layer is rebuilt for live control, the desktop is a live video feed, and spoken audio goes into the model as tokens.

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/clock-loop.svg" alt="Left: screenshot-infer loop about eleven minutes. Right: live video and audio on one session about two minutes" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 1. The clock changed. On the left the model waits for the turn to end while you talk. On the right new input enters in-flight computation.</em></p>

From a serving point of view, four things have to be true at once:

| Product behaviour | Serving requirement |
| --- | --- |
| It starts clicking while you are still talking | New input must enter **in-flight** computation, not wait for `response.done` |
| The screen never sits still | Vision is a stream, not one image per turn; KV has to be incremental |
| You change your mind, it changes direction | After a barge-in, played audio, in-flight tools, and stale queries need owners |
| It draws on the screen to explain itself | Output is not only PCM. Text, overlays, tools, and speech share one session |

Chat Completions cannot do this, and not because `stream: true` is too slow. `POST /v1/chat/completions` pins the input for that reply. A correction can be a second request, but the two requests do not share playback progress, an in-flight `call_id`, or a sliding visual window. Parallel requests are not yet a session: two lines can ring at once without sharing the conversation that is already underway.

Full duplex first means: **one long-lived session, both directions open.** Whether the model itself chooses LISTEN / SPEAK is an execution mode on that session, not a second serving stack.

## Production duplex is three problems on top of a demo

In the post we used a camera correction as the through-line: the assistant is describing a plane, you say you meant the bird on the left. That example makes the three clocks easy to see. At the conference I used a more production-like call — rescheduling an appointment. The TV is on. When the user says “okay” into the phone, it is not always clear whether they answered the assistant, someone in the house, or a line from the TV.

Three kinds of concurrency sit on one session:

1. **Who is being addressed.** Was that “okay” the user, or the room? If it was the user, were they answering the assistant or someone in the house? A reschedule also needs an explicit confirmation of the new date.
2. **Turn taking.** “I’d like to change it to…” trails off. While the assistant is recapping, the user cuts in: “No, Saturday.” Should a mid-sentence pause start a reply? How does the already-played “Friday” get into the next turn’s history?
3. **Late results.** A background lookup for Friday slots is still running after the user has switched to Saturday. When lookup A returns, is it still allowed to speak? An HTTP request does not know the session has moved on.

A demo often only needs barge-in. Production still has to ask: who spoke, how much was heard, and whether the background job still counts. All three require the **session to be a first-class object**: epoch, turn, playback ledger, and tool-call lifetime need exactly one owner.

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/interaction-modes.svg" alt="The same spoken correction under Chat Completions, turn-based duplex, and native duplex" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 2. One correction, three clocks. Chat Completions puts the correction in a second request. Turn-based duplex starts a new turn on the same session. Native duplex lets the new input change in-flight computation.</em></p>

## What the unified framework unified

The early duplex problems are spelled out clearly in [RFC #7181](https://github.com/vllm-project/vllm-omni/issues/7181), and I have run into them myself: two session state machines, one in serving and one in the engine; `AsyncOmni` bloated with duplex fields; `/v1/duplex` overlapping `/v1/realtime?duplex=1`; each model keeping both an engine extension and a serving adapter. Changing barge-in meant aligning fences on the WebSocket handler, the RPC boundary, and the Orchestrator. Miss one of those, and the incident is hard to debug.

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/unify-before-after.svg" alt="Before unification serving and engine each own a session; after, the handler is transport and the session lives on the runner" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 3. Two ledgers before, one authority after. A session can have only one owner.</em></p>

After the unification, a short list of rules determines how expensive the next model is to land:

```
① One session authority.
   DuplexEngineSession is owned only by DuplexSessionRunner, on the orchestrator loop.
   Everything above keeps a handle (session id, event queue, capabilities).
② A typed contract.
   Commands in are DuplexCommand; events out are DuplexEvent.
   Realtime JSON is derived by the codec. The handler and InlineDuplexClient share the conversion.
③ The turn-based stack has zero duplex vocabulary.
   Omni / AsyncOmni / Orchestrator no longer carry duplex fields.
   Deployment picks the stack with session_mode: duplex | turn. A query string does not switch engines.
④ Serving is transport.
   The handler owns the socket, envelope checks, attachment / resume / replay.
   It does not hold session state.
```

The public surface collapses to `WS /v1/realtime?duplex=1` (`/v1/duplex` is an alias), plus `POST /v1/chat/completions` when the plugin allows it. Chat uses the same stage weights without a session — ordinary turn-based generation on this engine, not a duplex fallback switch.

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/session-stack.svg" alt="Transport, session authority, model plugin, and Thinker/Talker/Code2Wav stages" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 4. One session authority, two execution modes. Native LISTEN/SPEAK and turn-based VAD commit differ in DuplexModelPlugin, not in the serving stack.</em></p>

The split I care about: **interface, interaction mode, and model execution are three layers, not one.** “Full duplex” is often heard as “the model talks and listens at once”. That is only one execution mode on the top layer. What the framework actually has to protect is the middle layer: whether or not the model yields on its own, the client can keep pushing microphone and camera audio while the assistant is still speaking.

| Layer | Owns | Does not own |
| --- | --- | --- |
| Transport | WebSocket, Realtime codec, resume token, replay | Turns, KV, playback history |
| Session runtime | Admission, mailbox order, epoch fence, VAD, playback, history, tool matching | Concrete LISTEN/SPEAK semantics |
| Model plugin | Capabilities, packing inputs, LISTEN/SPEAK or turn commit, retained state | Sockets and leases |
| Stage engines | Thinker / Talker / Code2Wav, or a single-stage audio head | Session ledgers |

The runner’s concurrency model is worth a separate line. Session state is unlocked because there is a single writer on the orchestrator loop. Slow work (decode, resample, VAD, `plugin.plan_append`) is not awaited inside the mailbox; it goes to the manager’s thread pool and re-checks `(epoch, turn_id)` before submit. A destructive cancel advances the epoch by default. Old stage requests are bound to the old fence and covered by abort. MiniCPM native interruption is the exception: the Thinker request is kept, and cancelled output is isolated with control units and model-turn filtering, so a correction does not have to throw the KV away. If every correction rebuilds the context, live collaboration quickly spends its latency budget.

## Two executions, four shared ledgers

From v0.34, one duplex session can run:

- **Native:** MiniCPM-o 4.5, Haru, Nemotron VoiceChat, PersonaPlex. New audio/video enters the model during generation. MiniCPM uses `LISTEN` / `SPEAK`; Haru emits speech or silence about every 133 ms.
- **Turn-based:** Qwen3-Omni, AURA v2, JoyAI. Each reply is built from committed input and retained history. Server VAD (Silero plus a silence policy) cuts turns; Semantic VAD (Smart Turn v3.2) scores candidate pauses for completion.

These are not “real” versus “fake” full duplex. The only difference is whether **new input changes in-flight computation or the next request.** Skydive’s “starts working while you are still talking” sits closer to native. Support, rescheduling, and turn-scoped tools are usually more controllable as turn-based + VAD. In production I would rather say: **the session layer must be duplex; the execution mode is chosen per model.** There is no need to pin every business flow to native just to sound more human. Native hands turn policy to the model; if the model takes over at a mid-sentence pause, the application almost has no observable gate.

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/four-ledgers.svg" alt="Four ledgers: input, response, playback, history" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 5. Four ledgers. Without an ack, history cannot treat audio as heard. This is closer to a correctness condition than an optimization.</em></p>

Both executions pay for four ledgers:

```
input ledger     microphone, camera, text fragments, posted on a clock
response ledger  identity of the current reply, whether it is still generating, which input it binds
playback ledger  how much the client actually heard. Without an ack, history cannot treat it as heard
history ledger   what the next prompt sees. Barge-in, truncation, and tool results write here
```

Plus a lease (idle TTL, disconnect grace, resume generation) and `DuplexFence(session_id, epoch, turn_id)`. Request staleness is epoch-based; session identity is the session id. That is the simplification after the RFC dropped incarnation counters: ids are allocated by the server and never reused for the engine’s lifetime; an unknown id is `unknown_session`.

VAD also has to sit in the right layer. Server VAD scores acoustic activity, not “has the user finished the thought”, and not “were they talking to the assistant”. Semantic VAD only adds a completion classifier at silence candidates; an incomplete prediction keeps buffering. In the current runtime both require `interrupt_response=true`; native auto-responding sessions reject `semantic_vad`. That restriction is reasonable: a native model is already sampling LISTEN/SPEAK. Stacking a server-side completion classifier on top lets two turn policies interfere with each other.

## Production problem 1: after a barge-in, calibrate what was heard

Cancel is not the hard part. The hard part is what the assistant is treated as having “said” in the next prompt.

The browser may already have seconds of audio queued. After the model yields or the server cancels, what the user heard and the token the GPU stopped on usually disagree. MiniCPM’s `response.listen` updates the listening state and **does not clear the playback queue** — that sentence is one I added in the blog PR. Stopping playback is a client action. If the server treats “the model went quiet” as “the user heard nothing”, the next turn will condition on assistant text the user never heard. The two sides slowly remember different conversations.

The turn-based path depends even more on that receipt. Qwen’s web client clears the queue on `input_audio_buffer.speech_started`; the server cancels any generation still in flight. Default `ack_only`: a fully played reply keeps its text, a partially played one keeps an empty assistant turn. Finer prefixes can be estimated from token rate, or aligned with an external ASR, then written back by `response_id`.

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/interrupt-history.svg" alt="Speech detection, turn cutting, playback.ack writeback, next turn on calibrated history" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 6. The engineering problem in barge-in is not cancel. It is played history. `playback.ack` is first-class, not optional.</em></p>

This is the same invariant as Skydive’s “user input has priority over agent input”. The product expresses it with a stop button, Escape, and overlaying the cursor. Serving needs a reliable playback cursor, or the dialogue the model sees and the dialogue the user lived will fork. Once the two sides drift, later tool calls run on the wrong world state: Friday is booked, and the user wanted Saturday.

## Production problem 2: background work must be revocable

In the reschedule story, looking up Friday slots is a background task. The user has already switched to Saturday, and Friday’s result will still come back — an HTTP request does not know the session has moved on. The question is often not whether to make a function call. It is whether a late success receipt still counts.

```
Capture   freeze the goal and the audiovisual evidence on a Work Item
Dispatch  route by call_id to a tool / agent / another model
Return    the result re-enters the originating session; the frontend decides when to speak
Revoke    still-Queued/Running A is cancelled; a late result for A is dropped
```

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/tool-revoke.svg" alt="Friday lookup dropped by generation number after the user switches to Saturday" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 7. The framework stops old generation. The app still has to stop old side effects. A tool is a generation-numbered side effect, not fire-and-forget.</em></p>

vLLM-Omni already supports “the model delegates, the result returns to the same session”. Applications still wire tools or agents; a full dispatch and delivery tracker is a Harness you hang off the side (in the slides I used the Venus Realtime Frontend + Harness diagram from Ant Group and Tsinghua). The invariant that belongs in the framework is:

- Input keeps flowing while the tool runs. A session must not collapse to half-duplex because of one HTTP tool call.
- Results match calls; duplicate or late `function_call_output` is rejected.
- Clients can `function_call.cancel`. Qwen writes cancellation and timeout as tool messages in a later prompt.

If Skydive still clicks the old menu after you change your mind, this path is broken. In a realtime session a tool is not fire-and-forget. The epoch fence stops old generation; the application still has to stop old side effects.

## Production problem 3: a visual stream is incremental KV, not per-frame prefill

Skydive turns the whole desktop into a live video feed. If serving runs a full visual prefill on every frame, the latency budget for live collaboration is spent quickly. Live-video incremental prefill is the path I added in vLLM-Omni; we wrote it into the post. In short: a video stream reuses overlap between successive frames in one session, rather than rebuilding on every new image.

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/video-prefill.svg" alt="Frames warm the KV pool; a query through APC computes only the miss suffix" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 8. Frames warm the prefix as they arrive; the actual query only pays the miss suffix. Public A/B: Thinker text TTFT p50 fell from 162.0 ms to 34.7 ms.</em></p>

The public A/B in my slides (two GPUs, one session, eight frames per query, six rounds, window not yet full): Thinker text TTFT p50 fell from 162.0 ms to 34.7 ms (APC off → APC + warmup). When the window fills, the oldest half is dropped and warmup restarts from the new prefix; unreferenced KV blocks are reclaimed LRU.

This is the same economics as text prefix cache, on a different clock. Text APC reuses a shared prefix across requests. A video stream reuses **overlap between successive frames in one session**. On Qwen3-Omni Thinker, turning Stage 0 APC on moved text-request throughput from 19.44 to about 34.3 req/s (two GPUs, concurrency 64, 49.4% prefix hit rate). On a hit, the Thinker computes only the miss suffix, then `materialize`s into the Talker. A multi-stage pipeline adds a second coverage question: a KV hit is not enough if hidden / mm fields the downstream stage needs are missing. That coverage gap is the part I keep coming back to in the prefix-cache follow-up RFC. A partial hit is often harder to debug than a complete miss.

For a Skydive-like load — the screen always moving, actions already in flight — without an incremental visual window, live collaboration quickly falls back to taking screenshots more often.

## Performance: the bottleneck moved from a decode step to a stage handoff

Full duplex rewrites the latency budget from “one decode step” to “first audio packet after the user starts speaking, while new input can still be consumed”. The optimizations therefore sit more on stage boundaries than on one more GEMM.

<p align="center">
  <img loading="lazy" src="/assets/img/duplex-omni/en/stage-handoff.svg" alt="One Thinker, two Talker replicas, two Code2Wav replicas; first audio waits on the slowest handoff" width="920" style="display:block;margin:0 auto;" />
</p>

<p align="center"><em>Figure 9. CUDA Graph is still required, but a graph is inside a stage. The first packet the user hears depends on whether the slowest handoff was hidden by a replica and an async chunk.</em></p>

MiniCPM-o 4.5’s speech path (the H100 Seed-TTS nightly in the post, decoupled from the pauses of a live conversation): mean audio RTF fell from 0.341 to 0.065 at concurrency 1, and from 1.540 to 0.150 at 8; mean time to first audio at 8 went from 4.14 s to 324 ms. Broken down, that is several independent changes stacked: paged KV + CUDA Graph on the Thinker’s audio encoder, multi-frame Talker steps, Code2Wav DiT fusion / whole-solver graphs / cross-voice batching / Euler steps cut from 10 to 5. Multi-frame steps help at low concurrency and can stall the scheduler at high concurrency — eight frames versus one, in a paired test, was −29.6% RTF at one request and +6.0% at 16. That inversion is common in duplex: sessions are long-lived, batch shapes flip with listen/speak, and there is rarely a knob that is always faster. When a knob seems to stop working, the session shape has usually already changed.

The Qwen3-Omni-30B-A3B chat-serving ablation (English Seed-TTS, 640 requests, five warmups, three GPUs, concurrency 64) shows the leverage of stage replicas more directly. This set is from my slides:

| | Batch baseline | + Graph / Async Chunk / Async Output / Stage Replicas |
| --- | --- | --- |
| Throughput | 2.2 req/s | 11.7 req/s (>5×) |
| Mean audio TTFP | 5,884 ms | 632 ms (−89%) |
| Mean audio RTF | 1.15 | 0.47 (−59%) |

The final profile runs two Talker replicas and two Code2Wav replicas. Thinker is the understanding bottleneck, the speech stages are the streaming bottleneck, and their best batch and SLO were never the same — the same sentence as [PD disaggregation]({% post_url 2026-09-19-推理INFRA方法论-06-pd-epd %}), with the stage names swapped for Thinker / Talker / Code2Wav. Async Chunk hands hidden states and codec tokens across in pieces so upstream and downstream overlap; Async Output takes connector-payload assembly off the Decode sync path. Replicas keep one speech stage from stalling the whole session.

My own read: **what is worth spending time on in Realtime Omni has already moved from “a single-step kernel” to “queues between stages + session-level scheduling”.** CUDA Graph is still required, but a graph is inside a stage. The first packet the user hears depends on whether the slowest handoff was hidden by a replica and an async chunk.

## Views

**1. Full duplex is a session model first, a model capability second.**
Without `DuplexEngineSession`, a native model is still wrapped as a sequence of Chat Completions. With a session, a turn-based model can be interrupted, calibrated, and resumed on the same WebSocket. Skydive shows the product ceiling of that session model. What open source still needs is not another Realtime JSON dialect. It is a single session authority.

**2. Native is not the completed form of turn-based.**
Native hands “should I speak” to the model, which lowers the latency floor and makes auditing harder. For support, rescheduling, and tools that write, I would rather have Server VAD / Semantic VAD as the gate, and let the model talk only after a commit. Both executions should keep coexisting. That is what the plugin seam is for. Sounding more natural is not the same as being easier to ship.

**3. `playback.ack` is closer to product correctness than barge-in.**
Being able to interrupt only means the pipe is connected. Whether the next sentence is still arguing about “Friday” depends on whether the played prefix was written back. Any Realtime implementation that treats PCM as fire-and-forget will drift after the first barge-in.

**4. Visual streams and audio streams are the same incremental problem.**
Audio has a chunk period and a codec frame; video has a frame window and a block hash. Both mean “compute only the new tail, keep the old KV”. Upgrading computer use from a screenshot loop to a live feed is, at the serving layer, treating vision as a duplex input clock rather than one image in the prompt.

**5. Tools need a generation number.**
The session stays up; requests change generation. A success receipt for an old `call_id` should not be played to the user by default. Realtime-agent correctness often does not depend on a smarter model. It depends on late results not reaching the speaker.

**6. Open source should align on the interaction shape, not clone Skydive.**
Desktop control, the safety stack, and overlay rendering are product. What to align on: continuous audiovisual input, session-scoped state, interruptible, revocable, resumable. The wire already stays close to OpenAI Realtime event names and adds video, playback, and resume in Tier 2/3. That path feels right to me: applications should not learn a private signalling dialect per open engine. Aligning on the interaction shape is enough; cloning a closed desktop agent is not the job.

**7. Full-duplex serving is largely there. The next hop looks more like speeding up CUA.**
CUA is [Computer-Using Agent](https://openai.com/index/computer-using-agent/), the name OpenAI gave the screenshot-and-mouse model behind Operator. The old loop is screenshot, infer, screenshot again. Skydive turns that into live video and streamed audio tokens; on OSWorld 2.1, the same GPT‑6.1 Terra family went from about 11 minutes per task to about 2. Session-level full duplex on our side is already enough. What is still unfinished is how this control loop leaves half-duplex screenshots for continuously shared context. Incremental visual prefill, stage handoff, and not clicking the old menu after a correction are all ways to speed up CUA. They are not another proof that the model can jump in.

## Four things still missing

I closed the conference talk on four evolutions. I have not changed my mind:

| Direction | What is missing | How I would accept it |
| --- | --- | --- |
| Scene awareness | Speaker, addressee, environmental speech | False-trigger rate on background voices |
| Dynamic placement | Per-stage scaling and rerouting under load | Single-GPU throughput, latency spikes |
| Controllable parallel work | Tracking, revision, and cancel during a conversation | Stale-result misuse, premature success announcements |
| Long sessions and recovery | Playback history, context budget, reconnect | Recovery rate, duplicate playback / event replay |

Two more items already sit in the post’s Next steps and are worth watching on their own: context compression on native models (keep tool results while compressing), and history policy after an interruption. A long-session test should not only ask whether the WebSocket can resume. It should ask whether, after compression, the model still remembers the pig on the charging case from three minutes ago — that is what the MiniCPM demo in the post is already examining, and it is not yet a stable benchmark. After the connection is back, you still have to see whether the model remembers the pig.

Response timing under multiple speakers and concurrent sessions is the Realtime SLO, not mean Seed-TTS RTF. RTF < 1 only says the speech stage can keep up with playback. Whether you can stop within 200 ms of a barge-in, and whether the next sentence uses the right history, is closer to the line that decides if a product can ship.

## References

- [Meet Skydive](https://openai.com/index/meet-skydive/) (OpenAI, 2026-12-14)
- [Computer-Using Agent](https://openai.com/index/computer-using-agent/) (OpenAI, 2025-01-23)
- [Full-Duplex Conversations with vLLM-Omni](https://vllm.ai/blog/vllm-omni-unified-duplex) · [blog PR #363](https://github.com/vllm-project/vllm-project.github.io/pull/363)
- [RFC #7181 Unified Full-duplex Framework](https://github.com/vllm-project/vllm-omni/issues/7181) · [design doc fullduplex.md](https://github.com/vllm-project/vllm-omni/blob/main/docs/design/fullduplex.md) · [Realtime Duplex API](https://github.com/vllm-project/vllm-omni/blob/main/docs/serving/realtime_duplex_api.md)
- [High-performance Realtime Omni Serving: production practice](https://github.com/InferMatrixLab/infermatrix-marketing/blob/main/vllm_omni/slides/20261212%20%E6%98%87%E8%85%BE%E8%BD%AF%E4%BB%B6%E5%BC%80%E6%BA%90%E5%A4%A7%E4%BC%9A/01%20%E9%AB%98%E6%80%A7%E8%83%BD%20Realtime%20Omni%20Serving%EF%BC%9A%E7%94%9F%E4%BA%A7%E5%AE%9E%E8%B7%B5_%E6%9C%80%E7%BB%88%E7%A8%BF.pptx) (Ascend open-source conference, 2026-12-12)
- [RFC #6494 Full-duplex serving roadmap](https://github.com/vllm-project/vllm-omni/issues/6494) · [RFC #7902 Omni prefix cache follow-ups](https://github.com/vllm-project/vllm-omni/issues/7902)
