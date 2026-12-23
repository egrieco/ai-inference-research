# Best Coding Models for Rust

*State of the market as of **late December 2026**. This is a fast-moving space — model versions, prices, and benchmark leaderboards change monthly. Current figures are compiled from independent public data (Artificial Analysis, Terminal-Bench 4.1, FrontierCode-AA 2.0), vendor documentation, and the historical sources listed below. The original shortlist ranks are retained for continuity, not as a newly verified universal ranking. Treat numbers as directional: different labs report on different harnesses and task sets.*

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

Every model in the original document and every model added in the comparison is linked here. Family pages contain the detailed criteria, benchmark highlights, providers, and best-for guidance. Current replacement models link to the same family pages as their predecessors; superseded versions remain documented on those pages.

| Model | Details page |
|---|---|
| Claude Opus 5.6 / Sonnet 5.6 (supersede Opus/Sonnet 5.5) | [Claude family](claude.md) |
| GPT-6.3 Astra | [OpenAI GPT family](openai-gpt.md) |
| Gemini 4 Carbon / Neon / Helium | [Google Gemini family](google-gemini.md) |
| DeepSeek V4.1 Flash 1214 / V4 Pro (superseded/routing) | [DeepSeek family](deepseek.md) |
| Mistral 5 Flash / Large 4 / 5 Nano | [Mistral family](mistral.md) |
| Kimi K3.1 Pro / K3.2 Flash / K3 / K2.6 | [Kimi family](kimi.md) |
| Qwen4 Max / Qwen3.8 (incl. Qwen3.8-27B local) | [Qwen family](qwen.md) |
| GLM 5.4 / GLM-5.3 family | [GLM family](glm.md) |
| Grok 4.7 / 4.6 | [Grok family](grok.md) |
| SubQ Savant 1.5 | [SubQ Savant 1.5](subq-savant.md) |
| INTELLECT-4 | [INTELLECT-4](intellect.md) |
| MiniMax M4 | [MiniMax M4](minimax.md) |
| Motif 3 | [Motif 3](motif.md) |

Mercury 3 (Inception Labs) has no detail page; see the wind-down note in [Model Comparison](#model-comparison).

## Company country and hosted inference providers

*Country of origin = the country of the training company's base (legal HQ, with nuance noted where relevant). Hosted inference routes are summarized here; provider-by-provider speed, price, and caps details live on the family pages linked below. **Provider choice affects throughput (tokens/second), input/output pricing, and caps/rate limits** — e.g., aggregator retail pricing can differ from first-party list price, and rate limits vary by provider and tier. Speed figures are measured differently across sources (Artificial Analysis end-to-end vs OpenRouter p50) and are dynamic; where a metric is not published or no independent figure was located, it is marked "Not published" / "Unavailable" / "Unknown" and is **not estimated**.*

| Model family | Training company | Country of origin | Hosted inference routes (summary) | Details |
|---|---|---|---|---|
| Claude | Anthropic, PBC | United States | First-party Anthropic API; OpenRouter | [Claude family](claude.md) |
| OpenAI GPT | OpenAI | United States | First-party OpenAI API; OpenRouter | [OpenAI GPT family](openai-gpt.md) |
| Google Gemini | Google / Alphabet (DeepMind) | United States | First-party Google AI Studio / Gemini API; OpenRouter | [Google Gemini family](google-gemini.md) |
| DeepSeek | Hangzhou DeepSeek AI | China | First-party DeepSeek API; OpenRouter, Fireworks, Together, SiliconFlow, Novita, Hyperbolic | [DeepSeek family](deepseek.md) |
| Mistral | Mistral AI SAS | France | First-party La Plateforme; OpenRouter, Together, Fireworks | [Mistral family](mistral.md) |
| Kimi | Beijing Moonshot AI | China | First-party Kimi/Moonshot API; OpenRouter, Fireworks, Together, SiliconFlow | [Kimi family](kimi.md) |
| Qwen | Alibaba Group / DAMO Academy | China | First-party Alibaba Cloud Model Studio; OpenRouter, Together, Fireworks, Groq, Cerebras, SiliconFlow, Novita | [Qwen family](qwen.md) |
| GLM | Z.AI Co., Ltd. (Zhipu) | China | First-party Z.ai API; OpenRouter, Fireworks, Together, SiliconFlow | [GLM family](glm.md) |
| Grok | xAI / SpaceXAI | United States | First-party xAI API; OpenRouter | [Grok family](grok.md) |
| SubQ Savant | Subquadratic, Inc. | United States | First-party SubQ API; OpenRouter | [SubQ Savant 1.5](subq-savant.md) |
| INTELLECT | Prime Intellect, Inc. | United States | First-party Prime Intellect API; OpenRouter | [INTELLECT-4](intellect.md) |
| MiniMax M4 | MiniMax Group Inc. | Cayman Islands / China | First-party MiniMax platform API; OpenRouter | [MiniMax M4](minimax.md) |
| Motif 3 | Motif Technologies | South Korea | No first-party API; OpenRouter / KT only | [Motif 3](motif.md) |
| Mercury 3 (winding down) | Inception Labs | United States | First-party Inception API only, fully available through December 28, 2026 (see wind-down note) | [Model Comparison](#model-comparison) |

**Country nuance notes:** MiniMax Group Inc. is incorporated in the Cayman Islands (listed parent) while its headquarters and principal place of business are in Shanghai, China. Prime Intellect is US-incorporated (San Francisco) but was German-founded and trains on globally distributed GPUs. Subquadratic is US-headquartered (San Francisco) with a workforce distributed across the US, UK, and UAE. xAI was acquired by SpaceX in 2026 and rebranded SpaceXAI (US entity, principal place of business Austin, Texas); "xAI" naming in older docs is historical.

## Model Comparison

*Last updated: December 2026.*

The original shortlist ranks (#1–#12) are **retained for continuity only** — they are historical labels from the previous guide, not a newly verified universal ranking. The original ranks mixed benchmark harnesses (Vibe Coding Index, Terminal-Bench 4, LiveBench, Vals SWE-bench) that are **not directly comparable** to each other or to the Artificial Analysis (AA) harnesses used below. Where an original entry has been superseded, the active replacement carries the original rank; where a claim no longer holds, the standout-quality text has been rewritten and evidence-qualified. Models added in the December 2026 comparison that were not in the original shortlist use "—" for original rank. Open-weight vs proprietary is noted per model (AA's openness classification); "Unavailable" / "Not published" means no independent figure was located rather than an invented value.

### Active models

These are the active models considered in this comparison; inclusion is not an endorsement. See the practical recommendation below for workload-specific guidance. Anthropic, OpenAI, and xAI models are **not** preferred (see [Non-preferred reference only](#non-preferred-reference-only)); superseded versions are listed separately under [Superseded models](#superseded-models).

#### Standard USD pricing and blended cost

Prices are USD per 1M tokens: input / cached input / output. **AA 7:2:1 blended combined** is calculated as `0.7 cached + 0.2 input + 0.1 output`; it is a comparison calculation, not a provider quote. Where a cached-input price is not published, the blended value is Artificial Analysis's own calculation. SubQ's temporary 50% launch-discount row is shown separately.

| Model | Country of origin | Original rank / current standout quality | Input $/1M | Cached $/1M | Output $/1M | AA 7:2:1 blended combined $/1M |
|---|---|---|---:|---:|---:|---:|
| SubQ Savant 1.5 | United States | — | .10 | .01 | .50 | .077 |
| SubQ Savant 1.5 (temporary 50% launch discount) | United States | — | .05 | .005 | .25 | .0385 |
| INTELLECT-4 | United States | — | .10 | .01 | .40 | .067 |
| MiniMax M4 | Cayman Islands / China | — | .80 | .05 | 3.10 | .505 |
| Mistral 5 Nano (open weights) | France | #12 — lowest output price and AA cost per task; single-GPU open-weight option, with modest independent coding scores | .10 | Not published (88% cache discount) | .30 | .0597 |
| DeepSeek V4.1 Flash 1214 — off-peak (open weights, MIT) | China | #5 — best open-weight value; fast, cheap per task | .15 | .003 | .60 | .092 |
| DeepSeek V4.1 Flash 1214 — peak (open weights, MIT) | China | #5 — best open-weight value; fast, cheap per task | .30 | .006 | 1.20 | .184 |
| Mistral 5 Flash (open weights) | France | #6 — low-cost open-weight agentic/coding option; independent coding scores trail DeepSeek 1214 | .21 | Not published (88% cache discount) | .60 | .12 |
| Kimi K3.2 Flash (proprietary per AA; announced pricing, limited public availability) | China | — | .30 | .006 | 1.20 | .184 |
| Kimi K3.1 Pro (open weights, license restrictions) | China | #7 — best open-weight agentic/tool-use; strong independent coding scores | 2.00 | Not published (90% cache discount) | 10.00 | 1.54 |
| Motif 3 (OpenRouter/KT, not first-party) | South Korea | — | .30 | .06 | 1.20 | .222 |
| Mistral Large 4 (open weights) | France | #11 — open weights with EU-friendly hosting; weak independent coding scores at its price | .70 | Not published (90% cache discount) | 2.10 | .40 |
| Qwen4 Max (proprietary per AA) | China | #8 — lower-priced hosted flagship; the open-weight local option is Qwen3.8-27B (Apache 2.0), still active | 1.50 | Not published (95% cache discount) | 4.50 | .80 |
| GLM 5.4 (proprietary per AA) | China | #9 — Z.ai's current flagship; published evidence does not support the old "best quality-to-cost among open weights" claim | 1.40 | .26 | 4.40 | .902 |
| Gemini Helium (proprietary; released Dec 18, 2026) | United States | — — newer high-volume coding option to evaluate; 1M context | 1.50 | .075 | 7.50 | 1.10 |
| Gemini 4 Neon (proprietary) | United States | #3 — frontier quality at a lower output price than the non-preferred reference vendors; huge context | 3.00 | .15 | 15.00 | 2.21 |
| Gemini 4 Carbon (proprietary) | United States | #3 — frontier quality at a lower output price than the non-preferred reference vendors; huge context | 4.00 | .20 | 20.00 | 2.94 |
| Mercury 3 (Inception Labs) — winding down | United States | — | Unavailable | Unavailable | Unavailable | Unavailable |

> **Mercury 3 (Inception Labs) — winding down:** the vendor's official notice states the Mercury API remains **fully available through December 28, 2026**. After that date you will no longer have access to the service or to any data submitted to it — API requests stop being served and platform/data access ends. It is **not** yet deactivated and is **not** a superseded model. Vendor-available context: 1M tokens. No independent Artificial Analysis metrics were located for Mercury 3. Source: https://docs.inceptionlabs.ai/support/wind-down

Motif 3 pricing is available through OpenRouter/KT, not first-party. Kimi K3.2 Flash pricing is announced, with limited public availability. Existing-model prices and their original per-token/per-task figures remain on the detailed pages; this table adds only the supplied comparison data and does not replace those figures.

#### Speed, intelligence, context, and cost per index task

| Model | Speed | AA Intelligence Index v5.1 | Context | AA cost per index task |
|---|---|---:|---:|---:|
| SubQ Savant 1.5 | 184 AA tokens/s or 80 OpenRouter tokens/s | 37 | 4.19M | $.89 |
| Mistral 5 Nano | 286 AA tokens/s | 33 | 1M | $.58 |
| DeepSeek V4.1 Flash 1214 | 223 AA tokens/s or 156 direct OpenRouter tokens/s | 38 max / 36 high | 1.048M | $.97 |
| Mistral 5 Flash | 141 AA tokens/s | 37 | 1M | $.99 |
| INTELLECT-4 | 163 OpenRouter tokens/s | Unavailable | 1.048M | Unavailable |
| Kimi K3.2 Flash | No public speed figure | 43 max | 1.048M | $1.54 |
| Kimi K3.1 Pro | 34 AA tokens/s (max) | 43 max | 1M | $4.59 |
| MiniMax M4 | 90 AA tokens/s or 79–121 OpenRouter tokens/s | 43 max / 37 low | 1M | $1.91 |
| Motif 3 | 65 OpenRouter tokens/s | No current AA index | 262K | Unavailable |
| Mistral Large 4 | 112 AA tokens/s | 24 | 1M | $2.77 |
| Qwen4 Max | 84 AA tokens/s | 39 | 984K | $3.72 |
| GLM 5.4 | 102 AA tokens/s or 54 direct OpenRouter tokens/s | 37 max / 27 low | 1.048M | $6.62 |
| Gemini 4 Carbon | 93 AA tokens/s | 55 (high) | 1M | $8.80 |
| Gemini 4 Neon | 133 AA tokens/s | 59 (xhigh) | 1M | $7.52 |
| Gemini Helium | 234 AA tokens/s (xhigh) | 55 xhigh / 50 high | 1M | $3.80 |
| Mercury 3 (Inception Labs) | Unavailable — no independent AA metrics located | Unavailable | 1M (vendor) | Unavailable |

Speed figures are provider- and effort-dependent; AA end-to-end measurements and OpenRouter p50 figures are not identical measurements. Context generally means combined input + output. In the AA Intelligence column, `max` / `high` / `low` / `xhigh` denote reasoning-effort settings.

#### Comparable independent coding benchmarks

Artificial Analysis coding results: Terminal-Bench 4.1 / FrontierCode-AA 2.0.

| Model | Terminal-Bench 4.1 | FrontierCode-AA 2.0 |
|---|---:|---:|
| Kimi K3.1 Pro | 68.2% | 25.5% |
| Gemini 4 Carbon | 66.2% | 40.6% |
| Gemini 4 Neon | 65.2% | 44.4% |
| Gemini Helium | 61.6% | 40.2% |
| Kimi K3.2 Flash | 57.1% | 30.3% |
| MiniMax M4 | 56.1% | 32.9% |
| DeepSeek V4.1 Flash 1214 | 53.0% | 28.4% |
| Qwen4 Max | 47.5% | 26.5% |
| GLM 5.4 | 46.5% | 28.2% |
| SubQ Savant 1.5 | 46.0% | 31.9% |
| Mistral 5 Flash | 44.4% | 24.9% |
| Mistral 5 Nano | 32.8% | 28.2% |
| Mistral Large 4 | 24.7% | 15.0% |

INTELLECT-4 has vendor-only DeepSWE 58.0% and Terminal-Bench 2.1 81.0% results; its own RLM harness is not comparable. Motif has AA Terminal-Bench 2.1 74.9%, SciCode 42.2%, and AA-LCR 76.0% results; Terminal-Bench 2.1 must not be compared directly with Terminal-Bench 4.1. Mercury 3 has no independent coding benchmarks located.

#### AA output tokens per task

| Model | AA output tokens per task |
|---|---:|
| Kimi K3.2 Flash | ~277K |
| SubQ Savant 1.5 | ~272K |
| DeepSeek V4.1 Flash 1214 | ~235K |
| MiniMax M4 | ~174K |
| Gemini Helium | ~166K |
| Gemini 4 Neon | ~158K |
| Mistral 5 Nano | ~137K |
| Mistral 5 Flash | ~135K |
| Gemini 4 Carbon | ~134K |
| Qwen4 Max | ~120K |
| Mistral Large 4 | ~101K |
| GLM 5.4 | ~87K |
| Kimi K3.1 Pro | ~81K |

Kimi's vendor warns about overexplaining/overthinking at Max. High verbosity raises effective cost per task even when per-token prices are low. No AA figure was located for INTELLECT-4, Motif 3, or Mercury 3; non-preferred reference models are covered in their own table.

### Non-preferred reference only

**These vendors are not preferred due to concerns about their leadership's ethics and corporate conduct. They are included for benchmark and pricing reference, not as recommendations.** Anthropic (Claude Opus 5.6 / Sonnet 5.6), OpenAI (GPT-6.3 Astra), and xAI (Grok 4.7) appear here only; they are not part of the practical recommendations above or below.

| Original rank | Model (vendor) | Country of origin | Input $/1M (cache discount) | Output $/1M | AA Intelligence Index v5.1 | Terminal-Bench 4.1 | FrontierCode-AA 2.0 | Speed | Context | AA cost per index task | Updated standout / assessment |
|---|---|---|---:|---:|---:|---:|---:|---|---:|---|---|
| #1 | Claude Opus 5.6 (Anthropic) | United States | $4.00 (95% cache discount) | $20 | 65 (#1/72) | 73.2% | 50.9% | 129 tok/s | 1M | $11.56 | Top AA intelligence and coding scores; the original "best overall intelligence & agentic planning" claim holds on AA metrics for the 5.6 version. But it is slow and very verbose (~199K output tokens/task, $11.56/task), and "best idiomatic Rust" is a harness-specific claim, not an independent measurement. |
| #2 | GPT-6.3 Astra (OpenAI) | United States | $8.00 (95% cache discount) | $40 | 61 (#4/72) | 66.2% | 48.4% | 53 tok/s | 1M | $8.06 | The original "#1 on terminal/agentic coding" claim comes from the LLMBenchmark Vibe Coding Index / Terminal-Bench 4 harness; on AA's independent Terminal-Bench 4.1 it is 66.2%, behind Claude Opus 5.6 (73.2%) and Kimi K3.1 Pro (68.2%). Very expensive per task. |
| #4 | Claude Sonnet 5.6 (Anthropic) | United States | $2.00 (95% cache discount) | $10 | 59 (#6/72) | 62.6% | 48.9% | 169 tok/s | 1M | $7.89 | Best price/performance within Anthropic's lineup at $10 output; strong independent coding benchmarks. |
| #10 | Grok 4.7 (xAI) | United States | $2.00 (75% cache discount) | $6 | 34 (xhigh) | 24.2% | 28.9% | 66 tok/s | 500K | $14.89 | The original "elite math/reasoning; excellent for algorithmic Rust" claim is not supported by independent coding benchmarks (Terminal-Bench 4.1 24.2%); it has the highest AA cost per index task in this reference set, and its context is 500K, not 1M. |

In the non-preferred table, `(#n/72)` is the model's AA Intelligence Index rank among 72 evaluated models; effort-level notation is explained above.

### Superseded models

Old versions only. None of these should be the default choice for new work; where a vendor still sells or routes to them, the status is noted. Details remain on the family pages linked below.

| Superseded model | Status / date | Current replacement | Details |
|---|---|---|---|
| Claude Opus 5.5 / Sonnet 5.5 (Anthropic) | Superseded Dec 21, 2026 by Opus 5.6 / Sonnet 5.6; the 5.5 models remain listed at the same prices ($20 / $10 output), and retirement of the 5.6 models is not sooner than Dec 21, 2027 | Claude Opus 5.6 / Sonnet 5.6 (see Non-preferred reference only) | [Claude family](claude.md); https://platform.claude.com/docs/en/models/overview |
| DeepSeek V4 Pro | Deprecated in practice: since 04:00 UTC Sept 14, 2026 all `deepseek-v4-pro` requests route to V4.1-Flash at V4.1-Flash rates until V4.1-Pro launches (not yet shipped as of mid-Dec 2026). Still listed/billed at $1.32 in / $3.96 out | DeepSeek V4.1 Flash 1214 (until V4.1-Pro ships) | [DeepSeek family](deepseek.md); https://api-docs.deepseek.com/news/news260910.md |
| DeepSeek V4.1 Flash (unversioned / base) | Superseded by checkpoint **V4.1-Flash-1214** (Dec 14, 2026); `deepseek-flash` now serves 1214 | DeepSeek V4.1 Flash 1214 | [DeepSeek family](deepseek.md); https://api-docs.deepseek.com/updates.md |
| Kimi K3 (July 2026) / K2.6 | Superseded by K3.1 Pro (Oct 23–24, 2026), K3.2 Flash (Dec 2026), and K2.7 Code (Jun 2026) | Kimi K3.1 Pro / K3.2 Flash / K2.7 Code | [Kimi family](kimi.md); https://artificialanalysis.ai/models/kimi-k3-1-pro |
| Qwen3.8 Max (flagship tier) | Superseded by Qwen4 Max (GA Nov 16, 2026; qwen4-max-preview retired Nov 25, 2026 and auto-routes to qwen4-max). **Qwen3.8-27B local model remains active and is not superseded** | Qwen4 Max (hosted); Qwen3.8-27B (local, Apache 2.0) | [Qwen family](qwen.md); https://docs.qwencloud.com/changelog/models |
| GLM-5.3 | Superseded by GLM 5.4 (released Dec 2, 2026 per AA and the vendor changelog — an earlier Nov 23 date was incorrect). GLM-5.3 and GLM-5.3-Flash **may still be sold** at the same prices; Z.ai provides a "migrate to GLM-5.4" guide | GLM 5.4 | [GLM family](glm.md); https://docs.z.ai/guides/overview/pricing |
| Grok 4.6 | Superseded by Grok 4.7 (Sep 21, 2026), xAI's current flagship | Grok 4.7 (see Non-preferred reference only) | [Grok family](grok.md); https://docs.grok.com/developers/models |

Mercury 3 (Inception Labs) is **not** superseded or retired: it is fully available through December 28, 2026 (see the wind-down note in the active comparison).

### Long-context evidence

- SubQ's vendor reports RULER 90.8% at 4M tokens; this is retrieval evidence, not proof of Rust coding quality.
- INTELLECT compacts its own context in its harness.
- Motif reports AA-LCR 76.0.
- No suitable public above-50% coding curves were found for MiniMax, Kimi, DeepSeek, GLM, Qwen, or Mistral.
- There is no universal 50% context cliff and no comparable Rust-specific result establishing a winner across these models.
- General research references: RULER (arXiv:2404.06654), NoLiMa (arXiv:2502.05167), and positional bias (arXiv:2508.07479).

### Practical recommendation

DeepSeek V4.1 Flash 1214 is the value/speed choice (open weights, MIT, $0.97 AA cost per index task, 223 tok/s); test Kimi K3.1 Pro and MiniMax M4 on hard tasks; consider SubQ Savant 1.5 for huge context; run an INTELLECT bake-off because independent evidence is limited. Among proprietary options, evaluate Gemini Helium for high-volume coding ($7.50/1M output, 234 AA tokens/s at xhigh, $3.80/task) alongside Gemini 4 Neon / Carbon, which retain stronger Terminal-Bench 4.1 scores (Neon 65.2%, Carbon 66.2%, Helium 61.6%). Helium was released December 18, 2026, so validate it on your own Rust workloads before standardizing. Do **not** default to GLM 5.4, Qwen4 Max, Mistral Large 4, or Motif 3 based on the published evidence reviewed here: GLM 5.4 (AA intelligence 37, $6.62/task), Qwen4 Max (39, $3.72/task, 23.7 min/task), Mistral Large 4 (24), and Motif 3 (no current AA index) all have weak or missing independent evidence at their prices. Mistral 5 Flash / 5 Nano are reasonable low-cost open-weight options to evaluate, with the caveat that their vendor-preview intelligence figures differ from AA's independent measurements. Mercury 3 is winding down after December 28, 2026 — do not plan new workloads on it. Anthropic, OpenAI, and xAI models are reference-only (see Non-preferred reference only) and are not recommended here. Treat these as directional recommendations, not a universal ranking.

## Other criteria & interesting points

- **Rust-specialized fine-tunes exist but don't beat the frontier.** There are open, Rust-tuned models (e.g., Strand-Rust-Coder-14B, built on Qwen-2.5-Coder; RustCoder; various HumanEval-Rust/RustEvo2 fine-tunes). They're great for learning and niche single-shot tasks, but general frontier models still win on real Rust work because they handle the *development loop* (plan → compile → fix), not just code completion.
- **"Compiles" is the bar, and that changes the game.** Rust's strict compiler turns AI coding into a verifiable loop: a model that reads `cargo check`/`cargo test` errors and iterates will beat a model that writes prettier first-shot code. This is why **agentic harness quality matters as much as model choice** — Claude Code, Codex CLI, Gemini CLI, Cursor, and open-source agents (Aider, OpenCode) can make a good model great. (Claude Code and Codex CLI are tooling from the non-preferred reference vendors; the recommendation here is about harness quality, not a vendor endorsement.)
- **Speed vs. quality tiers.** For interactive completion and high-volume work, the "Flash/Small/Lite" tiers are the real workhorses: SubQ Savant 1.5 ($0.50/1M output), DeepSeek V4.1 Flash 1214 (from $0.60/1M off-peak), Mistral 5 Flash ($0.60/1M), Kimi K3.2 Flash ($1.20/1M), and **Mistral 5 Nano ($0.30/1M)**. Use them for completion and boilerplate; reserve the top models for hard problems — this "routing" approach typically cuts coding spend 40–50% at equal quality. Realized savings depend on the workload and must be measured.
- **Token efficiency is the hidden cost driver.** The cheapest per-token model isn't always the cheapest per task. Historical vendor/harness figures for superseded versions — DeepSeek V4 Pro (~$0.10/solved), GLM-5.3 ($0.36/solved), Kimi K2.6 ($0.35/solved), Qwen3.8 Max ($1.26/solved) — are kept on the detail pages for continuity; for current versions use the AA cost-per-index-task column in the comparison above. Measure **cost per completed task**, not cost per token.
- **Context length matters for Rust.** Large crates and whole-workspace reasoning reward long contexts. SubQ Savant 1.5 (4.19M), INTELLECT-4 (1.048M), Kimi K3.1 Pro (1M), Kimi K3.2 Flash (1.048M), Gemini Helium/4 Carbon/4 Neon (1M), DeepSeek V4.1 Flash 1214 (1.048M), GLM 5.4 (1.048M), Qwen4 Max (984K), and Mistral 5 Nano/Flash/Large 4 (1M) all let an agent hold an entire repo in memory. (The GPT-6 family at ~1M is a non-preferred reference vendor.)
- **Local / self-hosted privacy tier.** If Rust code can't leave your machine (proprietary kernels, HFT, defense, embedded), the leading options are **DeepSeek V4.1 Flash 1214** (MIT), **Qwen3.8-27B** (24 GB GPU, Apache 2.0 — still active), **Mistral 5 Nano / 5 Flash / Large 4** (open weights), and **Kimi K3.1 Pro** (open weights with license restrictions). Note: AA currently classifies **GLM 5.4 as proprietary** (weights not available), so do not assume GLM 5.4 is self-hostable even though earlier GLM variants were open-weight — verify the license for any specific GLM version before planning around it. All of these run on standard vLLM/Ollama/llama.cpp stacks.
- **Caveat on benchmarks.** Vendor-reported numbers (especially on -Bench and SWE-bench) vary by harness. This list leans on independent aggregations (Vals, LiveBench, llmbenchmark, Artificial Analysis) where possible, but always validate on your own Rust codebase and prompts before standardizing. **Mistral 5 Nano/Flash numbers were preview figures from Mistral's own model cards and harnesses** (e.g., AA Intelligence Index 40.4 / 35.7 as reported at launch); AA's independent current measurement is lower (Flash 37, Nano 33), so treat the vendor figures as directional and prefer the AA columns in the tables above.
- **The Rust "meme" is real, with a caveat.** "If it compiles, it's correct" is false — but AI-generated Rust that compiles is far more likely to be correct than in dynamically typed languages. The best workflow: let the agent generate, run `cargo test` + `cargo clippy`, and feed failures back. Every top-tier model above is at its best in that loop.

## Sources
- Corporate / country-of-origin sources (accessed Dec 2026): Anthropic — https://www.linkedin.com/company/anthropicresearch ; OpenAI — https://www.linkedin.com/company/openai ; Mistral AI — https://mistral.ai/legal ; DeepSeek — https://en.wikipedia.org/wiki/DeepSeek_(company) ; Moonshot AI — https://en.wikipedia.org/wiki/Moonshot_AI ; Alibaba/DAMO Academy — https://damo.alibaba.com ; Z.AI (Zhipu) — https://zhipuai.cn/en/contact ; SpaceXAI (xAI) — https://en.wikipedia.org/wiki/SpaceXAI ; Subquadratic — https://subq.ai/about ; Prime Intellect — https://en.wikipedia.org/wiki/Prime_Intellect ; MiniMax Group — https://ir.minimax.io/corporate-information/company-profile ; Motif Technologies — https://www.motiftech.io ; Inception Labs — https://inceptionlabs.ai/docs/terms-of-use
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
- DeepSeek V4 Pro routing / V4.1 Flash 1214 updates: https://api-docs.deepseek.com/news/news260910.md and https://api-docs.deepseek.com/updates.md
- GLM pricing: https://docs.z.ai/guides/overview/pricing
- Qwen model changelog: https://docs.qwencloud.com/changelog/models
- Grok models: https://docs.grok.com/developers/models
- Claude model overview: https://platform.claude.com/docs/en/models/overview
- Google Gemini pricing, model documentation, and release notes: https://aistudio.google.com/docs/pricing ; https://aistudio.google.com/docs/models/gemini-helium ; https://aistudio.google.com/docs/changelog
- Google Gemini deprecations: https://aistudio.google.com/docs/deprecations
- Mercury 3 (Inception Labs) API wind-down: https://docs.inceptionlabs.ai/support/wind-down
- Artificial Analysis model pages: https://artificialanalysis.ai/models/subq-savant-1-5 ; https://artificialanalysis.ai/models/minimax-m4 ; https://artificialanalysis.ai/models/kimi-k3-2-flash ; https://artificialanalysis.ai/models/kimi-k3-1-pro ; https://artificialanalysis.ai/models/deepseek-v4-1-flash ; https://artificialanalysis.ai/models/glm-5-4 ; https://artificialanalysis.ai/models/motif-3 ; https://artificialanalysis.ai/models/mistral-5-0-flash ; https://artificialanalysis.ai/models/mistral-5-0-nano ; https://artificialanalysis.ai/models/mistral-large-4 ; https://artificialanalysis.ai/models/qwen4-max ; https://artificialanalysis.ai/models/gemini-4-carbon ; https://artificialanalysis.ai/models/gemini-4-neon ; https://artificialanalysis.ai/models/gemini-helium ; https://artificialanalysis.ai/models/claude-opus-5-6 ; https://artificialanalysis.ai/models/claude-sonnet-5-6 ; https://artificialanalysis.ai/models/gpt-6-3-astra ; https://artificialanalysis.ai/models/grok-4-7
- OpenRouter: https://openrouter.ai/subquadratic/subq-savant-1.5 ; https://openrouter.ai/minimax/minimax-m4 ; https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214 ; https://openrouter.ai/z-ai/glm-5.4
