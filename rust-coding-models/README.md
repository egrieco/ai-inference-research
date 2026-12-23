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

## Model details index

Every model in the original document and every model added in the December 2026 comparison is linked here. Family pages contain the detailed criteria, benchmark highlights, providers, and best-for guidance.

| Model | Details page |
|---|---|
| Claude Opus 5.5 | [Claude family](claude.md) |
| Claude Sonnet 5.5 | [Claude family](claude.md) |
| GPT-6.3 Astra | [OpenAI GPT family](openai-gpt.md) |
| Gemini 4 Carbon / Neon | [Google Gemini family](google-gemini.md) |
| DeepSeek V4.1 Flash / V4 Pro / V4.1 Flash 1214 | [DeepSeek family](deepseek.md) |
| Mistral 5 Flash / Large 4 / 5 Nano | [Mistral family](mistral.md) |
| Kimi K3.1 Pro / K3 / K2.6 / K3.2 Flash | [Kimi family](kimi.md) |
| Qwen4 Max / Qwen3.8 | [Qwen family](qwen.md) |
| GLM-5.3 family / GLM 5.4 | [GLM family](glm.md) |
| Grok 4.6 / 4.7 | [Grok family](grok.md) |
| SubQ Savant 1.5 | [SubQ Savant 1.5](subq-savant.md) |
| INTELLECT-4 | [INTELLECT-4](intellect.md) |
| MiniMax M4 | [MiniMax M4](minimax.md) |
| Motif 3 | [Motif 3](motif.md) |

## December 2026 model comparison

### Original top 12 at a glance

*This is the original shortlist retained from the previous guide, not a newly verified ranking. The additional December 2026 comparison appears below; figures from different sources and harnesses should not be treated as directly comparable.*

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

### Model lifecycle notes (December 2026)

- **Clearly superseded entries** (per vendor documentation; all models below remain listed, none removed):
  - **Claude Opus 5.5 / Sonnet 5.5** → superseded by **Claude Opus 5.6 / Sonnet 5.6** (released Dec 21, 2026, same $20/$10 output pricing).
  - **DeepSeek V4.1 Flash (unversioned/base)** → superseded by checkpoint **V4.1-Flash-1214** (Dec 14, 2026); `deepseek-flash` now serves 1214. **DeepSeek V4 Pro** is being phased out: from Sept 14, 2026 `deepseek-v4-pro` requests route to V4.1-Flash at Flash rates until V4.1-Pro launches (not yet shipped as of mid-Dec 2026).
  - **Kimi K3 (July 2026) / K2.6** → superseded by **K3.1 Pro** (Oct 24, 2026), **K3.2 Flash** (Dec 22, 2026), and **K2.7 Code** / K2.8 Preview.
  - **Qwen3.8 family (flagship tier)** → superseded by **Qwen4 Max** (GA Nov 16, 2026; qwen4-max-preview retired Nov 25, 2026). The Qwen3.8-27B local model remains available.
  - **GLM-5.3** → superseded by **GLM 5.4** (Nov 23, 2026), Z.ai's new flagship; GLM-5.3-Flash remains a featured model.
  - **Grok 4.6** → superseded by **Grok 4.7** (Sep 21, 2026), xAI's current flagship.
- **Mercury 3 (Inception Labs) deactivation:** the official Mercury API wind-down notice states the API is fully available **through December 28, 2026**; after that date API requests stop being served and platform/data access ends. Source: https://docs.inceptionlabs.ai/support/wind-down

### Standard USD pricing and blended cost

Prices are USD per 1M tokens: input / cached input / output. **AA 7:2:1 blended combined** is calculated as `0.7 cached + 0.2 input + 0.1 output`; it is a comparison calculation, not a provider quote. SubQ's temporary 50% launch-discount row is shown separately.

| Model | Input $/1M | Cached $/1M | Output $/1M | AA 7:2:1 blended combined $/1M |
|---|---:|---:|---:|---:|
| SubQ Savant 1.5 | .10 | .01 | .50 | .077 |
| SubQ Savant 1.5 (temporary 50% launch discount) | .05 | .005 | .25 | .0385 |
| INTELLECT-4 | .10 | .01 | .40 | .067 |
| MiniMax M4 | .80 | .05 | 3.10 | .505 |
| Motif 3 (OpenRouter/KT, not first-party) | .30 | .06 | 1.20 | .222 |
| Kimi K3.2 Flash (announced pricing; limited public availability) | .30 | .006 | 1.20 | .184 |
| DeepSeek V4.1 Flash 1214 — off-peak | .15 | .003 | .60 | .092 |
| DeepSeek V4.1 Flash 1214 — peak | .30 | .006 | 1.20 | .184 |
| GLM 5.4 | 1.40 | .26 | 4.40 | .902 |

Motif 3 pricing is available through OpenRouter/KT, not first-party. Kimi K3.2 Flash pricing is announced, with limited public availability. Existing-model prices and their original per-token/per-task figures remain on the detailed pages; this table adds only the supplied comparison data and does not replace those figures.

### Speed, intelligence, context, and cost per index task

| Model | Speed | AA Intelligence Index v5.1 | Context | AA cost per index task |
|---|---|---:|---:|---:|
| SubQ Savant 1.5 | 184 AA tokens/s or 80 OpenRouter tokens/s | 37 | 4.19M | $.89 |
| INTELLECT-4 | 163 OpenRouter tokens/s | Unavailable | 1.048M | Unavailable |
| MiniMax M4 | 90 AA tokens/s or 79–121 OpenRouter tokens/s | 43 max / 37 low | 1M | $1.91 |
| Motif 3 | 65 OpenRouter tokens/s | No current AA index | 262K | Unavailable |
| Kimi K3.2 Flash | No public speed figure | 43 max | 1.048M | $1.54 |
| DeepSeek V4.1 Flash 1214 | 223 AA tokens/s or 156 direct OpenRouter tokens/s | 38 max / 36 high | 1.048M | $.97 |
| GLM 5.4 | 102 AA tokens/s or 54 direct OpenRouter tokens/s | 37 max / 27 low | 1.048M | $6.62 |

Speed figures are provider- and effort-dependent; AA end-to-end measurements and OpenRouter p50 figures are not identical measurements. Context generally means combined input + output.

### Comparable independent coding benchmarks

Artificial Analysis coding results: Terminal-Bench 4.1 / FrontierCode-AA 2.0.

| Model | Terminal-Bench 4.1 | FrontierCode-AA 2.0 |
|---|---:|---:|
| Kimi K3.2 Flash | 57.1% | 30.3% |
| MiniMax M4 | 56.1% | 32.9% |
| DeepSeek V4.1 Flash 1214 | 53.0% | 28.4% |
| GLM 5.4 | 46.5% | 28.2% |
| SubQ Savant 1.5 | 46.0% | 31.9% |

INTELLECT-4 has vendor-only DeepSWE 58.0% and Terminal-Bench 2.1 81.0% results; its own RLM harness is not comparable. Motif has AA Terminal-Bench 2.1 74.9%, SciCode 42.2%, and AA-LCR 76.0% results; Terminal-Bench 2.1 must not be compared directly with Terminal-Bench 4.1.

### AA output tokens per task

| Model | AA output tokens per task |
|---|---:|
| Kimi K3.2 Flash | ~277K |
| SubQ Savant 1.5 | ~272K |
| DeepSeek V4.1 Flash 1214 | ~235K |
| MiniMax M4 | ~174K |

Kimi's vendor warns about overexplaining/overthinking at Max.

### Long-context evidence

- SubQ's vendor reports RULER 90.8% at 4M tokens; this is retrieval evidence, not proof of Rust coding quality.
- INTELLECT compacts its own context in its harness.
- Motif reports AA-LCR 76.0.
- No suitable public above-50% coding curves were found for MiniMax, Kimi, DeepSeek, or GLM.
- There is no universal 50% context cliff and no comparable Rust-specific result establishing a winner across these models.
- General research references: RULER (arXiv:2404.06654), NoLiMa (arXiv:2502.05167), and positional bias (arXiv:2508.07479).

### Practical recommendation

DeepSeek is the value/speed choice; test Kimi and MiniMax on hard tasks; consider SubQ for huge context; run an INTELLECT bake-off because independent evidence is limited; do not default to GLM 5.4 or Motif 3 based on the published evidence reviewed here. Treat these as directional recommendations, not a universal ranking.

## Other criteria & interesting points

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

## Additional comparison sources

- SubQ Savant 1.5: https://subq.ai/subq-savant-1-5
- INTELLECT-4: https://openrouter.ai/prime-intellect/intellect-4 and https://www.primeintellect.ai/blog/intellect-4
- MiniMax M4 pricing: https://platform.minimax.io/docs/pricing/overview
- Motif 3: https://openrouter.ai/motif-technologies/motif-3
- Kimi K3.2 Flash: https://www.kimi.com/en/blog/kimi-k3-2-flash
- DeepSeek pricing: https://api-docs.deepseek.com/quick_start/pricing/
- GLM pricing: https://docs.z.ai/guides/overview/pricing
- Mercury 3 (Inception Labs) API wind-down: https://docs.inceptionlabs.ai/support/wind-down
- Artificial Analysis model pages: https://artificialanalysis.ai/models/subq-savant-1-5 ; https://artificialanalysis.ai/models/minimax-m4 ; https://artificialanalysis.ai/models/kimi-k3-2-flash ; https://artificialanalysis.ai/models/deepseek-v4-1-flash ; https://artificialanalysis.ai/models/glm-5-4 ; https://artificialanalysis.ai/models/motif-3
- OpenRouter: https://openrouter.ai/subquadratic/subq-savant-1.5 ; https://openrouter.ai/minimax/minimax-m4 ; https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214 ; https://openrouter.ai/z-ai/glm-5.4
