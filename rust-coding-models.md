# Best Coding Models for Rust

*State of the market as of **late December 2026**. This is a fast-moving space — model versions, prices, and benchmark leaderboards change monthly. The rankings below are compiled from independent, public data (Terminal-Bench 4, SWE-bench Pro / Vals, the Vibe Coding Index, LiveCodeBench, and cross-lab evaluations), Rust-specific code benchmarks (SWE-bench Multilingual, HumanEval-Rust, RustEvo2), and vendor documentation. Treat numbers as directional: different labs report on different harnesses and task sets.*

---

## Why Rust is different

Rust is the most demanding mainstream language for AI code models, and it rewards different qualities than Python or JavaScript work:

- **The borrow checker doesn't forgive.** A model must reason about ownership, lifetimes, `Send`/`Sync`, and borrow errors before generating code — not just fix them after `cargo check` fails.
- **Idiomatic Rust is scarce in training data.** Most public code is C/Python/JavaScript, so models default to non-idiomatic patterns (`clone()` everywhere, `unwrap()` abuse, C-style loops). The best models specifically "know" Rust idioms: iterators, `?` error propagation, trait bounds, `match` exhaustiveness, `From`/`TryFrom`, RAII, and the modern crate ecosystem (tokio, axum, serde, rayon, clap…).
- **Ecosystem churn.** Crates evolve quickly; a model with a stale knowledge cutoff will confidently emit deprecated APIs. Models with long context windows and rigorous "read the crate docs / run the tests" loops do much better.
- **The compiler is your test harness.** Because Rust's type system is so strict, "compiles + passes tests" is a high bar — which makes AI-generated Rust *more* verifiable than other languages, but also means an AI that can't iterate against `cargo check`/`cargo test` feedback is nearly useless for real work.

That last point is why **agentic coding models win for Rust**: the best "Rust model" is rarely the one with the best single-shot code generation. It's the one that can plan across files, generate, run the compiler, read the error, and fix it in a loop.

## Criteria

Each model below is rated on the axes you asked for:

| Criterion | What it means for Rust |
|---|---|
| **Intelligence** | Handles hard problems: complex multi-file plans, tricky lifetime/ownership situations, deep trait hierarchies, architectural decisions, migrations (C++/TS → Rust). |
| **Code quality** | Produces correct, idiomatic, well-structured, well-factored Rust — not just code that compiles. Minimal `.clone()`/`.unwrap()`; proper error handling; idiomatic iterators and traits; clean module boundaries. |
| **Speed** | Fastest inference and generation speed — tokens/sec and time-to-first-token, plus how quickly an agent can iterate through compile-fix loops. |
| **Efficiency** | Most work per token: correct on the first try, doesn't pad output, uses long context effectively, avoids wasted exploration in agent loops. |
| **Cost** | Lowest per-token price, and lowest cost per completed task (a cheap model that fails often ends up expensive). |
| **Other** | Anything else worth knowing: open weights, local/self-hosted capability, context length, data residency, ecosystem/tooling integration. |

## Top 12 at a glance

| # | Model | Maker | Output $/1M | Standout quality |
|---|---|---|---|---|
| 1 | **Claude Opus 5.5** | Anthropic | $20 | Best overall intelligence & agentic planning for hard Rust work |
| 2 | **GPT-6.3 Astra** | OpenAI | $40 | #1 on terminal/agentic coding; superb for Rust CLI & migrations |
| 3 | **Gemini 4 Carbon / Neon** | Google | $20 / $15 | Frontier quality at a lower price; huge context |
| 4 | **Claude Sonnet 5.5** | Anthropic | $10 | Best frontier price/performance daily driver |
| 5 | **DeepSeek V4.1 Flash / V4 Pro** | DeepSeek | $0.50 / ~$4 | Best open-weight value; #1 algorithms/competitive Rust |
| 6 | **Mistral 5 Flash** | Mistral AI | $0.60 | Open-weight agentic/coding model matching DeepSeek/Qwen/GLM at tiny size; safest refusals |
| 7 | **Kimi K3.1 Pro** | Moonshot AI | $10 (K2.6: $4) | Best open-weight agentic/tool-use; superb cost per task |
| 8 | **Qwen4 Max / Qwen3.8** | Alibaba (Qwen) | ~$4 | Cheap, huge context, strong Rust + great local 27B option |
| 9 | **GLM-5.3** | Z.ai | $4.40 | Best quality-to-cost among open weights; strong SWE-bench |
| 10 | **Grok 4.6 / 4.7** | xAI | $6 | Elite math/reasoning; excellent for algorithmic Rust |
| 11 | **Mistral Large 4** | Mistral AI | $2.10 | Fast, cheap, open, enterprise/EU-friendly |
| 12 | **Mistral 5 Nano** | Mistral AI | $0.30 | Best single-GPU open-weight Rust model; cheapest capable option on this list |

---

# 1. Claude Opus 5.5 — Anthropic

**The default answer for serious Rust work.** Opus is Anthropic's flagship and consistently tops composite intelligence and agentic-coding indexes. For Rust specifically — where a single bad lifetime decision compounds across a crate — the extra planning and reasoning capacity pays for itself.

### Criteria
- **Intelligence: ★★★★★ (best-in-class).** The strongest model for hard, multi-file problems: architectural design, complex refactors, `unsafe`-adjacent reasoning, and long-horizon agent runs. Claude Opus 5 (the previous version) holds a 97.0% on the independent Vals SWE-bench Verified board.
- **Code quality: ★★★★★.** Anthropic models are consistently rated the most idiomatic for Rust — proper `?` propagation, iterators, and trait design rather than "C-in-Rust."
- **Speed: ★★★☆.** Opus is not the fastest; it's a heavyweight reasoning model. Fine for a few hard problems, slow for high-volume work.
- **Efficiency: ★★★★☆.** Efficient in *intent* — it frequently gets Rust right on the first or second attempt, which saves more tokens than its verbose output costs. ~$15.17 per solved LiveBench coding task.
- **Cost: ★★★☆.** $20 per 1M output tokens. Not cheap, but among the **lowest cost per completed hard task** because it solves in fewer attempts.

### Benchmark highlights
- Vibe Coding Index: **83.2** (rank 3 overall)
- Terminal-Bench 4: **65.2%**
- Vibe Code Bench: **78.5%** · LiveBench Coding: **79.3%** · FrontierCode: **54.6%**
- Output: **$20/1M**; ~$15.17 per solved task (LiveBench)

### Providers (all primary access routes)
- **Anthropic API** (console.anthropic.com) — first-party; also powers **Claude Code**, Anthropic's agentic CLI, which is one of the most popular ways to work on Rust repos.
- **Amazon Bedrock** (AWS) — managed, enterprise-governed access.
- **Google Cloud Vertex AI** — managed access on GCP.
- **Microsoft Azure AI Foundry** — Claude models are offered via Azure.
- **OpenRouter** — unified aggregator API (pay-as-you-go, one key for many models).
- *Also available as the model backend inside many tools:* Cursor, GitHub Copilot, Zed, Warp, Sourcegraph Cody, Replit, Lovable, and others.

### Best for
Borrow-checker-heavy work, refactors, multi-crate projects, designing trait hierarchies, `unsafe` code review, long-running agent tasks, and "explain why this compiles" reasoning.

---

# 2. GPT-6.3 Astra — OpenAI

**The best terminal/agentic coder you can buy.** Astra leads the Vibe Coding Index and Terminal-Bench 4 — the benchmarks that most resemble real "make the Rust project build and pass tests" agent loops. If your Rust work is CLI-heavy (which most of it is), this is the model that finishes the job.

### Criteria
- **Intelligence: ★★★★★.** Frontier reasoning; OpenAI's strongest model line. Excellent at long-horizon autonomy and big codebase operations (the GPT-6 family ships a ~1.05M-token context window).
- **Code quality: ★★★★☆.** Very strong, though Rust purists generally rate Anthropic slightly higher on idiom purity. Excellent at writing correct code that passes `cargo test`.
- **Speed: ★★★★☆.** Fast for a frontier model; OpenAI's infrastructure and the Codex-aware serving path give strong token throughput.
- **Efficiency: ★★★★☆.** Strong first-attempt accuracy, especially on agentic/terminal tasks. ~$18.34 per solved LiveBench coding task.
- **Cost: ★★☆.** $40 per 1M output tokens — the priciest on this list. Justified only for hard tasks; use a cheaper model for trivial completion work.

### Benchmark highlights
- Vibe Coding Index: **90.3** — **#1 overall**
- Terminal-Bench 4: **68.7%** — **#1 overall**
- Vibe Code Bench: **85.2%** · LiveBench Coding: **88.6%**
- Output: **$40/1M**; ~$18.34 per solved task (LiveBench)
- Note: the sibling **GPT-6.2 Sol** (~$10/1M) is a cheaper tier with nearly the same code quality; and the **Codex CLI** (gpt-5.x-Codex / GPT-6) is OpenAI's dedicated agentic coding harness — extremely popular for Rust terminal work.

### Providers (all primary access routes)
- **OpenAI API** (platform.openai.com) — first-party; also powers **Codex CLI** and the Codex app.
- **Microsoft Azure OpenAI Service / Azure AI Foundry** — OpenAI's primary enterprise channel; Codex runs on Azure.
- **GitHub Copilot** — Codex-powered; the standard IDE integration.
- **Amazon Bedrock** — AWS now hosts the GPT-6 family (e.g., GPT-6.1 Sol) and GPT-5.x/Codex models with enterprise governance.
- **OpenRouter** — aggregator access.
- *Also available inside:* Cursor (at API list price), and other OpenAI-compatible tools.

### Best for
Terminal/agentic workflows (run tests → read errors → fix loop), large migrations (TypeScript/C++ → Rust), long-running autonomous coding sessions, and "I have a failing crate, go make it green."

---

# 3. Gemini 4 Carbon / Neon — Google

**Frontier quality at a friendlier price.** Google's Gemini 4 line closes the gap to the leaders while undercutting them on price, and it has the giant context window (≈1M tokens) that lets an agent hold an entire Rust workspace in its head. **Carbon** is the premium tier ($20/1M output); **Neon** is nearly as good for less ($15/1M output).

### Criteria
- **Intelligence: ★★★★★.** Frontier-level reasoning and tool use. Gemini has long been one of the strongest models for agentic coding and codebase-wide understanding.
- **Code quality: ★★★★☆.** Strong and idiomatic; pairs extremely well with the 1M-token context for whole-repo Rust work.
- **Speed: ★★★★☆.** Consistently high throughput on Google's infrastructure; the Flash variants (see "Other picks") are among the fastest frontier models available.
- **Efficiency: ★★★★☆.** Excellent context utilization; very good first-attempt rate. ~$20.62 (Carbon) / ~$12.99 (Neon) per solved LiveBench coding task.
- **Cost: ★★★★☆.** $20/$15 per 1M output — better value than Opus/Astra at near-frontier quality.

### Benchmark highlights
- **Gemini 4 Carbon:** Vibe Coding Index **81.0** · Terminal-Bench 4 **63.1%** · Vibe Code Bench **75.8%** · LiveBench Coding **83.3%** · **$20/1M** output.
- **Gemini 4 Neon:** Vibe Coding Index **80.6** · Terminal-Bench 4 **61.6%** · Vibe Code Bench **80.2%** · LiveBench Coding **79.0%** · **$15/1M** output.

### Providers (all primary access routes)
- **Google AI Studio / Gemini Developer API** — first-party; includes the free **Gemini Code Assist** tier for individuals.
- **Google Cloud Vertex AI** — managed enterprise access.
- **OpenRouter** — aggregator access.
- **Cursor** — Gemini is offered as a model choice inside Cursor.
- **GitHub Copilot** — Gemini is available as an alternative model to Codex.
- *Also on:* various cloud resellers and enterprise AI platforms that expose Gemini.

### Best for
Whole-repo understanding, very long context (large monorepos, many crates), cost-sensitive frontier teams, and anyone who wants near-top quality without the top price.

---

# 4. Claude Sonnet 5.5 — Anthropic

**The best daily driver in the frontier tier.** Sonnet is Anthropic's mid-size flagship: ~80% of Opus capability at half the price and noticeably faster. For most day-to-day Rust work, it's the model most engineers should default to.

### Criteria
- **Intelligence: ★★★★☆.** Strong planning and agentic ability — the current default model in many coding tools (e.g., Cursor) for good reason.
- **Code quality: ★★★★★.** Same Anthropic idiom quality as Opus; excellent Rust output.
- **Speed: ★★★★☆.** Faster than Opus; good for interactive use and moderate agent loops.
- **Efficiency: ★★★★☆.** Excellent balance; ~$13.96 per solved LiveBench coding task.
- **Cost: ★★★★☆.** **$10/1M** output — the best price/performance in Anthropic's lineup.

### Benchmark highlights
- Vibe Coding Index: **80.0**
- Terminal-Bench 4: **64.1%** (vendor-reported 70.6% on Terminal-Bench 4.0; 55.5% on CursorBench 4.0)
- Vibe Code Bench: **80.9%** · LiveBench Coding: **68.7%** · FrontierCode: **52.1%**
- Output: **$10/1M**; ~$13.96 per solved task (LiveBench)

### Providers
- **Anthropic API** (console.anthropic.com) — first-party; default model in **Claude Code**.
- **Amazon Bedrock** (AWS).
- **Google Cloud Vertex AI**.
- **Microsoft Azure AI Foundry**.
- **OpenRouter**.
- *Also available inside:* Cursor (its most common default), GitHub Copilot, Zed, Warp, Sourcegraph Cody, Replit, and others.

### Best for
Everyday Rust development — writing features, fixing borrow errors, reviewing PRs, CLI tools, crate work — when you want frontier quality without Opus-level cost.

---

# 5. DeepSeek V4.1 Flash / V4 Pro — DeepSeek

**The open-weight value king, and the Rust-algorithm champion.** DeepSeek is the strongest open-weights lab, and the V4 line is startlingly good for the price. **V4.1 Flash** is the cheapest capable frontier-class model on this list ($0.50/1M output) and the **V4 Pro** is the global #1 on algorithm/competitive benchmarks (LiveCodeBench 96.4% on the Vals board) — which is exactly the kind of reasoning Rust data-structure and systems work demands. Both are MIT-licensed and self-hostable.

### Criteria
- **Intelligence: ★★★★☆.** Frontier-tier for open weights. V4 Pro's LiveCodeBench score (96.4%) beats every closed model on algorithm-heavy work.
- **Code quality: ★★★★☆.** Very strong; the best open-weights Rust output, especially for algorithms, data structures, and systems code. Occasionally less polished than Anthropic on idiom cleanliness.
- **Speed: ★★★★☆.** V4.1 Flash is fast (a "Flash" tier); V4 Pro is slower (~38 tok/s on the direct API), but runs anywhere you can host it.
- **Efficiency: ★★★★★.** Outstanding token economy — V4 Pro at **$0.10 per solved LiveBench task** is the cheapest per-task figure on the entire board.
- **Cost: ★★★★★.** V4.1 Flash: **$0.50/1M output** (off-peak even lower). V4 Pro: $3.96/1M output. Both MIT. Nothing else at this price comes close.

### Benchmark highlights
- **V4.1 Flash (1214):** Vibe Coding Index **71.0** · Vibe Code Bench **72.9%** · LiveBench **67.3%** · **$0.50/1M** output · ~$0.44 per solved task. Vendor reports 90.6% on Terminal-Bench 2.1 (independent Vals measurement: 74.5%).
- **V4 Pro (0813):** SWE-bench (Vals) **96.4%** · LiveCodeBench **96.4%** · **$3.96/1M** output · **~$0.10 per solved task** · MIT · 1.6T-parameter MoE (49B active).

### Providers
- **DeepSeek API** (platform.deepseek.com) — first-party.
- **Fireworks AI** — fast hosted serving.
- **Together AI** — hosted serving.
- **OpenRouter** — aggregator access.
- **NVIDIA NIM** — enterprise deployment.
- **SiliconFlow, Novita, Hyperbolic**, and other inference clouds.
- **Self-hosted** — open weights on Hugging Face; run with vLLM, SGLang, Ollama, or llama.cpp (full data control, offline).

### Best for
Budget-sensitive teams, self-hosting / data sovereignty, algorithmic and data-structure Rust, competitive programming, and high-volume CI-integrated coding.

---

# 6. Mistral 5 Flash — Mistral AI (preview)

**The strongest open-weight newcomer, and the EU favorite for agentic Rust.** Mistral 5 Flash is the larger of the two "NemoChonk" siblings — a 422B-total / 24B-active Mixture-of-Experts model, pre-trained with NVIDIA through the Nemotron Coalition and post-trained by Mistral. It matches the latest DeepSeek/Qwen/GLM open models on intelligence at a fraction of their footprint (and of Mistral Large 4's price), pairs that with the industry's best safety refusals, and ships under an open-weight license — a combination that makes it a leading pick for teams that want frontier-class open weights without Chinese-vendor concerns.

### Criteria
- **Intelligence: ★★★★☆.** AA Intelligence Index **40.4** (vs 40.6 for DeepSeek V4.1 Flash; above GLM-5.3, and it outperforms every US-built open-weight model at a much smaller parameter count). Strong multi-step reasoning, built explicitly for agentic and extended coding assignments.
- **Code quality: ★★★★☆.** This is Mistral's dedicated coding/agent model — expected to be its best Rust output to date, with clean, idiomatic generation. Preview-stage polish may still trail Anthropic on subtle lifetime/trait cases.
- **Speed: ★★★★☆.** Fast serving on Mistral/OpenRouter/vLLM; ships 3-token multi-token-prediction speculative decoding to speed generation.
- **Efficiency: ★★★★☆.** 1M-token context lets an agent hold a whole Rust workspace; good first-attempt behavior in agentic loops.
- **Cost: ★★★★★.** **$0.60/1M output** ($0.21/M input, $0.025/M cached) — DeepSeek V4.1 Flash territory, at near-top open-weight quality.

### Benchmark highlights
- AA Intelligence Index: **40.4** (vs DeepSeek V4.1 Flash 40.6; GLM-5.3 40.1)
- Artificial Analysis Coding Agent Index v2.1: **43.1** (Mistral "Vibe" harness; vs DeepSeek V4.1 Flash 49.0 in DeepSeek's own harness — different harnesses, so treat as directional)
- Mistral preliminary Cyber Index v1: **65.0** (vs DeepSeek V4.1 Flash 56.8); refuses 97.7–100% of malicious cyber requests across benchmarks
- Output: **$0.60/1M**; preview API $0.21/M input · $0.025/M cached
- Context: **1M tokens**; multimodal (text + images); ~50 languages

### Providers
- **Mistral platform (La Plateforme) / Le Chat** — first-party; preview live Dec 17, 2026.
- **OpenRouter** — aggregator access.
- **Hugging Face** — open weights (Mistral Ecosystem Open-Weight 5 license, a modified MIT), self-host via Mistral's vLLM fork.
- Hardware: ~8×H100 / 4×H200 / 2×B200 / 2×B300.

### Best for
Agentic Rust (autonomous multi-file fixes, run-compile-fix loops), extended coding assignments, EU data residency, open-weight deployment, and teams that want DeepSeek-class intelligence with minimal cyber-safety risk.

---

# 7. Kimi K3.1 Pro — Moonshot AI

**Best open-weight agentic coder.** Moonshot's Kimi line is built for tool use and agentic loops, which makes it a natural fit for Rust's compiler-driven workflow. Kimi K2.6 remains a phenomenal value ($4/1M output, ~$0.35 per solved task); the newer K3.1 Pro pushes quality to near-frontier levels while keeping open weights.

### Criteria
- **Intelligence: ★★★★☆.** Strong agentic reasoning and tool-calling; one of the few open models that genuinely competes with closed frontier models on long multi-step tasks.
- **Code quality: ★★★★☆.** Very good; makes solid idiomatic Rust and iterates well against compiler feedback.
- **Speed: ★★★★☆.** Fast — Kimi K2.6 measured ~85 tok/s on Fireworks. K3 is a 2.8T-parameter MoE (cluster-class), so smaller variants serve faster.
- **Efficiency: ★★★★★.** Excellent token economy; K2.6 at ~$0.35 per solved task is among the cheapest per-task figures anywhere.
- **Cost: ★★★★☆.** K3.1 Pro: **$10/1M** output. K2.6: **$4/1M** output (the sweet spot for cost-sensitive agentic work).

### Benchmark highlights
- **K3.1 Pro:** Vibe Coding Index **71.5** · Terminal-Bench 4 **63.6%** · Vibe Code Bench **71.5%** · **$10/1M** output · ~$3.29 per solved task.
- **K3 (July 2026):** SWE-bench (Vals) **93.4%** · vendor-reported 88.3% on Terminal-Bench 2.1 · $15/1M output · ~$0.81 per solved task.
- **K2.6:** SWE-bench (Vals) **76.2%** · **$4/1M** output · **~$0.35 per solved task** · ~85 tok/s.

### Providers
- **Moonshot AI API** (platform.moonshot.cn; Kimi app/Chat) — first-party.
- **Fireworks AI** — official hosting partner; ~2× faster than the direct API on K2.x.
- **Together AI** — hosts Kimi K2/K3.
- **OpenRouter** — aggregator access.
- **NVIDIA NIM** — enterprise deployment.
- **SiliconFlow** and other Chinese/global inference clouds.
- **Self-hosted** — open weights (Modified MIT for K2.x; custom license for K3) on Hugging Face; run with vLLM/SGLang.

### Best for
Agentic Rust work (autonomous fixing, multi-file edits, tool use), cost-sensitive frontier-quality teams, and anyone who wants open weights for a coding agent.

---

# 8. Qwen4 Max / Qwen3.8 — Alibaba (Qwen)

**Cheap, huge context, and the best local option.** Qwen's coding line (including the popular Qwen3-Coder family) is strong, cheap, and Apache-2.0 licensed. **Qwen3.8-27B** is the best Rust model you can run on a single 24 GB GPU — ideal for local, private, offline Rust work.

### Criteria
- **Intelligence: ★★★★☆.** Strong for the price; excellent at Rust code generation and structure. Qwen3.8 Max scores 85.6% on SWE-bench (Vals).
- **Code quality: ★★★★☆.** Good idiomatic Rust; Qwen models are among the best open options for Rust-specific idioms (and the Qwen-2.5-Coder base powers several Rust-specialized fine-tunes).
- **Speed: ★★★★☆.** Flash variants are fast; the 27B local model is serviceable on a 24 GB GPU (~15–20 tok/s).
- **Efficiency: ★★★★☆.** Good token economy; $1.26 per solved task on Qwen3.8 Max.
- **Cost: ★★★★★.** Qwen4 Max ~**$4.28/1M** output; Qwen3.8 Max $6/1M; local Qwen3.8-27B is **free to self-host** (or $2.55/1M on API). Apache 2.0.

### Benchmark highlights
- **Qwen4 Max:** Vibe Coding Index **65.3** · Terminal-Bench 4 **48.5%** · Vibe Code Bench **74.0%** · ~$4.28/1M output.
- **Qwen3.8 Max (0902):** SWE-bench (Vals) **85.6%** · $6/1M output · $1.32 per solved task.
- **Qwen3.8-27B (local):** SWE-bench (Vals) **86.0%** · Terminal-Bench 2.1 **73.0%** · 262K-token native context (extensible to 1M) · ~16.5 GB at Q4 quantization.

### Providers
- **Alibaba Cloud Model Studio / DashScope API** — first-party.
- **Together AI** — hosted serving.
- **Fireworks AI** — hosted serving.
- **OpenRouter** — aggregator access.
- **Groq / Cerebras** — ultra-fast inference on Qwen models (e.g., Qwen3-Coder-480B on Cerebras).
- **SiliconFlow, Novita**, and other inference clouds.
- **Self-hosted / local** — Apache 2.0 weights on Hugging Face; run the 27B on a 24 GB GPU via Ollama/llama.cpp, or the larger MoE models with vLLM.

### Best for
Local/offline Rust development, budget teams, high-context workloads (huge crates), and anyone who wants Apache-2.0 freedom to fine-tune or deploy anywhere.

---

# 9. GLM-5.3 — Z.ai (Zhipu)

**Best quality-to-cost ratio among open weights.** In independent evaluations (e.g., Faros' 211-task test), GLM-5.x models delivered the best quality per dollar on real engineering work, and GLM-5.3 posts a remarkable 95.4% on SWE-bench (Vals) — the highest open-weight SWE number on this list.

### Criteria
- **Intelligence: ★★★★☆.** Excellent; consistently near the top of open-weight agentic leaderboards.
- **Code quality: ★★★★☆.** Strong; good Rust output and solid tool use. Slightly less "polished" than Claude on very subtle idiom cases.
- **Speed: ★★★★☆.** The FLM-5.3 Flash variant is extremely fast and cheap.
- **Efficiency: ★★★★★.** **$0.36 per solved task** on GLM-5.3 (and $0.02 on the Flash tier) — exceptional token economy.
- **Cost: ★★★★★.** GLM-5.3: **$4.40/1M** output. GLM-5.3 Flash: **$0.50/1M** output, ~$0.02 per solved task. MIT-style open licensing for many variants.

### Benchmark highlights
- **GLM-5.3:** Vibe Coding Index **65.7** · SWE-bench (Vals) **95.4%** · Terminal-Bench 4 **38.9%** · **$4.40/1M** output · **$0.36 per solved task**.
- **GLM-5.3 Flash:** Terminal-Bench 4 **37.4%** · SWE-bench (Vals) **92.0%** (from the Flash card) · **$0.50/1M** output · **$0.02 per solved task**.
- **GLM-5.2:** SWE-bench (Vals) **82.8%** · $4.40/1M · $0.86 per solved task.

### Providers
- **Z.ai API** (z.ai / open.bigmodel.cn) — first-party (Zhipu's BigModel platform).
- **Fireworks AI** — hosted serving.
- **Together AI** — hosted serving.
- **OpenRouter** — aggregator access.
- **SiliconFlow** and other inference clouds.
- **Self-hosted** — GLM-5.x FP8/FP16 weights on Hugging Face; run with vLLM/SGLang (open weight, ideal for data-sensitive deployments).

### Best for
Cost-per-task-obsessed teams, long-context agentic work, open-weight enterprise deployment, and CI-integrated coding at scale.

---

# 10. Grok 4.6 / 4.7 — xAI

**The reasoning and math specialist.** Grok spends heavily on reasoning, and it shows: 95.6% on SWE-bench (Vals) and a very strong record on mathematical/algorithmic benchmarks. For Rust that is algorithm-heavy — graph traversals, complex data structures, performance-critical systems design — Grok is a legitimately great pick. It's also deeply integrated with X and available on xAI's own cloud and via enterprise OEM deals.

### Criteria
- **Intelligence: ★★★★☆.** Elite reasoning, especially for math-heavy algorithmic work; strong at breaking down hard problems into steps.
- **Code quality: ★★★★☆.** Very good; occasionally over-engineers, but output is consistently correct and well-structured.
- **Speed: ★★★★☆.** Good serving speed on xAI's stack.
- **Efficiency: ★★★★☆.** Solid; ~$0.82 per solved task on Grok 4.6.
- **Cost: ★★★★☆.** **$6/1M** output — reasonable for the quality tier.

### Benchmark highlights
- **Grok 4.6:** Vibe Coding Index **57.1** · SWE-bench (Vals) **95.6%** · LiveBench **48%** · **$6/1M** output · ~$0.82 per solved task.
- **Grok 4.7:** Vibe Coding Index **56.7** · Vibe Code Bench **69.1%** · Terminal-Bench 4 **28.8%** · $6/1M output.
- (Grok's strength is concentrated in reasoning/algorithmic benchmarks rather than terminal-agent benchmarks, so pair it with a strong agent harness.)

### Providers
- **xAI API** (console.x.ai) — first-party; also powers Grok inside X/macOS.
- **OpenRouter** — aggregator access.
- **Cursor** — Grok models are included in Cursor's model pool.
- **AICC** and other multi-model aggregator hubs (e.g., ai.cc's Grok hub).
- **Enterprise on-prem** — xAI models deployed via the Dell xAI factory / xAI private cloud for data-sensitive customers.

### Best for
Algorithm-heavy Rust, competitive programming, math-intensive systems work, and teams that want xAI's reasoning strength at a moderate price.

---

# 11. Mistral Large 4 — Mistral AI

**The fast, open, EU-friendly finisher.** Mistral Large 4 is quick, cheap, open-weight, and headquartered in Europe — which matters for GDPR/data-residency requirements. It's not the absolute top of the leaderboards, but for everyday Rust completion, review, and moderate agentic work at a fraction of the cost, it's a strong workhorse.

### Criteria
- **Intelligence: ★★★☆.** Solid mid-frontier; good at routine-to-moderate Rust work, less suited to the hardest architectural problems.
- **Code quality: ★★★★☆.** Clean, idiomatic output; Mistral's coding models (including the Codestral line) are well-regarded for quality-per-parameter.
- **Speed: ★★★★★.** One of the fastest frontier-tier models; excellent for interactive completion and latency-sensitive workflows.
- **Efficiency: ★★★★☆.** Good; ~$1.37 per solved task.
- **Cost: ★★★★★.** **$2.10/1M** output — cheap for what you get; open weights mean $0 marginal cost if you self-host.

### Benchmark highlights
- Vibe Coding Index: **52.7** · Terminal-Bench 4: **27.8%** · Vibe Code Bench: **63.7%** · LiveBench: **56%** · FrontierCode: **39.4%**
- Output: **$2.10/1M**; ~$1.37 per solved task.

### Providers
- **Mistral API (La Plateforme)** — first-party (console.mistral.ai); also powers the Le Chat app.
- **Azure AI Foundry** — Mistral is a first-class model on Azure.
- **Amazon Bedrock** — Mistral models available.
- **Google Cloud Vertex AI** — Mistral available.
- **Snowflake Cortex** — enterprise data-platform integration.
- **Together AI / Fireworks AI** — hosted open-weight serving.
- **OpenRouter** — aggregator access.
- **Self-hosted** — open weights (Apache 2.0) on Hugging Face; easy to run locally.

### Best for
High-volume completion and review, latency-sensitive workflows, EU data residency, and teams that want a cheap open model that's fast enough for interactive use.

---

# 12. Mistral 5 Nano — Mistral AI (preview)

**The best single-GPU open-weight Rust model.** Nano is the compact "NemoChonk" — a 95B-total / 7B-active MoE model that runs entirely on one Hopper GPU (H100/H200, ~63 GB MXFP4 checkpoint). Mistral pitches it as the heir to Mistral 7B: frontier-class intelligence at roughly 1/10th the size of an average frontier model, built for high-volume, latency- and cost-sensitive work.

### Criteria
- **Intelligence: ★★★★☆.** AA Intelligence Index **35.7** — above Claude Haiku 5.5 (~34.6) and far above other compact open models (Qwen3.8 Flash Next 28.2). Remarkable for a model with only 7B active parameters.
- **Code quality: ★★★★☆.** Handles routine-to-moderate Rust well and iterates efficiently against compiler feedback. Hard borrow-checker/architectural problems still belong to the front-runners, but for a model this size the output is excellent.
- **Speed: ★★★★★.** Tiny active parameter count means very fast inference — ideal for interactive completion and high-volume agent loops.
- **Efficiency: ★★★★★.** Excellent token economy and a single-GPU footprint make it one of the cheapest models to run per task.
- **Cost: ★★★★★.** **$0.30/1M output** ($0.105/M input, $0.0125/M cached) — the cheapest capable open model on this list.

### Benchmark highlights
- AA Intelligence Index: **35.7** (vs Claude Haiku 5.5 ~34.6; Qwen3.8 Flash Next 28.2)
- Cyber defense (preliminary, Artificial Analysis Cyber Index): ties the top open-model score on defensive tasks — matching a model **28× its size** — with the industry's highest refusal rates for malicious requests
- Single NVIDIA Hopper GPU; 1M-token context; trained from scratch on 21T tokens (two-phase curriculum)
- Output: **$0.30/1M**; preview API $0.105/M input · $0.0125/M cached

### Providers
- **Mistral platform (La Plateforme) / Le Chat** — first-party.
- **OpenRouter** — aggregator access.
- **Hugging Face** — open weights (Mistral Ecosystem Open-Weight 5 license), self-host via Mistral's vLLM fork on one H100/H200.

### Best for
Cost-sensitive high-volume Rust work, private/offline single-GPU deployments, latency-sensitive interactive completion, and teams wanting a cheap open model with strong safety behavior.

---

# Other criteria & interesting points

- **Rust-specialized fine-tunes exist but don't beat the frontier.** There are open, Rust-tuned models (e.g., Strand-Rust-Coder-14B, built on Qwen-2.5-Coder; RustCoder; various HumanEval-Rust/RustEvo2 fine-tunes). They're great for learning and niche single-shot tasks, but general frontier models still win on real Rust work because they handle the *development loop* (plan → compile → fix), not just code completion.
- **"Compiles" is the bar, and that changes the game.** Rust's strict compiler turns AI coding into a verifiable loop: a model that reads `cargo check`/`cargo test` errors and iterates will beat a model that writes prettier first-shot code. This is why **agentic harness quality matters as much as model choice** — Claude Code, Codex CLI, Gemini CLI, Cursor, and open-source agents (Aider, OpenCode) can make a good model great.
- **Speed vs. quality tiers.** For interactive completion and high-volume work, the "Flash/Small/Lite" tiers are the real workhorses: Gemini 3.8 Flash ($3.75/1M, very fast), Claude Haiku 5.5 ($0.50/1M), GPT-6 Luna ($0.50/1M), GLM-5.3 Flash ($0.50/1M), MiniMax M3.1 Flash, and now **Mistral 5 Nano ($0.30/1M)**. Use them for completion and boilerplate; reserve the top models for hard problems — this "routing" approach typically cuts coding spend 40–50% at equal quality.
- **Token efficiency is the hidden cost driver.** The cheapest per-token model isn't always the cheapest per task. DeepSeek V4 Pro ($0.10/solved), GLM-5.3 ($0.36/solved), Kimi K2.6 ($0.35/solved), and Qwen3.8 Max ($1.26/solved) all undercut models with higher raw quality because they finish in fewer attempts. Measure **cost per completed task**, not cost per token.
- **Context length matters for Rust.** Large crates and whole-workspace reasoning reward long contexts. Gemini and the GPT-6 family (~1M tokens), plus Qwen (262K native → 1M), DeepSeek V4 (1M), Kimi (256K), and **Mistral 5 Nano/Flash (1M)**, all let an agent hold an entire repo in memory.
- **Local / self-hosted privacy tier.** If Rust code can't leave your machine (proprietary kernels, HFT, defense, embedded), the leading options are **DeepSeek V4 Pro** (MIT), **Qwen3.8-27B** (24 GB GPU, Apache 2.0), **GLM-5.x** (open weights), **Kimi K2.x/K3**, **Mistral Large 4**, and the new **Mistral 5 Nano** (single H100/H200) / **Mistral 5 Flash** (multi-GPU). All run on standard vLLM/Ollama/llama.cpp stacks.
- **Caveat on benchmarks.** Vendor-reported numbers (especially on -Bench and SWE-bench) vary by harness. This list leans on independent aggregations (Vals, LiveBench, llmbenchmark, Artificial Analysis) where possible, but always validate on your own Rust codebase and prompts before standardizing. **Mistral 5 Nano/Flash numbers are preview figures from Mistral's own model cards and harnesses** (e.g., Flash's 43.1 Coding Agent Index was run in Mistral's "Vibe" harness, vs 49.0 for DeepSeek V4.1 Flash in DeepSeek's own harness); external red teaming and independent Artificial Analysis verification were still pending at launch, so treat them as directional.
- **The Rust "meme" is real, with a caveat.** "If it compiles, it's correct" is false — but AI-generated Rust that compiles is far more likely to be correct than in dynamically typed languages. The best workflow: let the agent generate, run `cargo test` + `cargo clippy`, and feed failures back. Every top-tier model above is at its best in that loop.

## Sources
- Laura (Mistral AI), "Mistral 5: Nano and Flash," mistral.ai/news/mistral-5/ (Dec 17, 2026); Mistral 5 Flash/Nano model cards on Hugging Face; TechCrunch, "Mistral takes aim at China's open AI dominance with two new models" (Dec 17, 2026); WIRED, "Mistral Thinks Its New Open-Weight AI Models Are Cheap Enough to Leapfrog China's" (Dec 17, 2026); SiliconANGLE and The Next Web launch coverage (Dec 17, 2026).
- LLMBenchmark.ai — Vibe Coding Index & coding leaderboard, read Dec 17, 2026 (benchmarks: Terminal-Bench 4, Vibe Code Bench, SWE-bench/Vals, LiveBench Coding, FrontierCode, WebDev Arena; API prices; cost-per-solved).
- Vals AI SWE-bench Verified board; LiveBench; Artificial Analysis (throughput/quality aggregations).
- DataCamp, "Best LLM for Coding in 2026"; CodingFleet, "Best AI Models for Rust Coding" (SWE-bench Multilingual Rust rankings); Faros.ai open-vs-frontier study (GLM/Kimi/Qwen/DeepSeek).
- AWS News Blog / Azure Learn / OpenAI developer docs / OpenRouter / Fireworks / Together / Google (provider availability).
- Rust-specific: HumanEval-Rust (Diverso AI Lab), RustEvo2 (arXiv:2503.16922), Strand-Rust-Coder tech report (Hugging Face).
