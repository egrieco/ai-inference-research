# Claude models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** Anthropic, PBC — San Francisco, California, **United States**. (Sources: https://www.linkedin.com/company/anthropicresearch ; https://platform.claude.com)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| Anthropic API (first-party, platform.claude.com) | *Reference, model-level:* AA end-to-end 129 tok/s (Opus 5.6), 169 tok/s (Sonnet 5.6) | Opus 5.6: $4 in / $20 out; Sonnet 5.6: $2 in / $10 out (95% cache discount); 1M context | Tiered by usage tier — Start tier: 4,000 RPM / 2M input / 400K output tokens per minute for Opus 5.6 & Sonnet 5.6; monthly spend caps $500 (Start) / $1,000 (Build) / $200,000 (Scale) |

Managed-cloud and aggregator routes (AWS Bedrock, Vertex AI, Azure AI Foundry, OpenRouter) are listed in the Providers sections below; their per-route speed, price, and limits are not published in the sources reviewed.

**Apps (not inference APIs):** Claude Code, Cursor, GitHub Copilot, Zed, and others bundle the model. **Self-hosting:** No — Claude weights are proprietary.

**Sources:** https://platform.claude.com/docs/en/models/overview ; https://platform.claude.com/docs/en/api/rate-limits ; https://artificialanalysis.ai/models/claude-opus-5-6 ; https://artificialanalysis.ai/models/claude-sonnet-5-6 (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## Claude Opus 5.5 — Anthropic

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

## Claude Sonnet 5.5 — Anthropic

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
