# Mistral models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** Mistral AI SAS — Paris, **France** (registered office 15 rue des Halles, 75001 Paris). (Sources: https://mistral.ai/legal ; https://annuaire-entreprises.data.gouv.fr)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| Mistral API / La Plateforme (first-party, console.mistral.ai) | *Reference, model-level:* AA end-to-end 286 tok/s (5 Nano), 141 tok/s (5 Flash), 112 tok/s (Large 4) | Preview (Dec 17, 2026) — 5 Nano: $0.105 in / $0.30 out (cached $0.0125); 5 Flash: $0.21 in / $0.60 out (cached $0.025); Large 4: $0.70 in / $2.10 out; all 1M context | Per-workspace tiered limits (requests per second + tokens per minute/month); a restrictive free API tier exists; current limits shown at console.mistral.ai/limits |

Managed-cloud and aggregator routes (Azure AI Foundry, Bedrock, Vertex AI, Snowflake Cortex, OpenRouter, Together, Fireworks) are listed in the Providers sections below; their per-route metrics are not published in the sources reviewed.

**Apps (not inference APIs):** Le Chat (first-party consumer app) bundles the model. **Self-hosting:** Yes, per model — 5 Flash / 5 Nano under the Mistral Ecosystem Open-Weight 5 license; Large 4 under Apache 2.0 (open weights on Hugging Face).

**Sources:** https://mistral.ai/news/mistral-5/ ; https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview ; https://docs.mistral.ai/deployment/laplateforme/tier ; https://artificialanalysis.ai/models/mistral-5-0-nano ; https://artificialanalysis.ai/models/mistral-5-0-flash ; https://artificialanalysis.ai/models/mistral-large-4 (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## Mistral 5 Flash — Mistral AI (preview)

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

## Mistral Large 4 — Mistral AI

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

## Mistral 5 Nano — Mistral AI (preview)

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
