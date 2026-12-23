# Google Gemini models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** Google / Alphabet (Google DeepMind) — Mountain View, California, **United States**. (Sources: https://aistudio.google.com ; Google corporate information)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| Gemini Developer API / AI Studio (first-party, aistudio.google.com) | *Reference, model-level:* AA end-to-end 93 tok/s (4 Carbon), 133 tok/s (4 Neon), 234 tok/s (Helium, xhigh) | Carbon: $4 in / $20 out; Neon: $3 in / $15 out; Helium: $1.50 in / $7.50 out; all 1M context. **Helium is available on a free tier; Carbon/Neon require a paid tier** | Tiered by usage tier (Free–Tier 3) in RPM / TPM / requests-per-day, plus spend-based limits; per-model limits are shown in the AI Studio rate-limit dashboard |

Managed-cloud and aggregator routes (Vertex AI, OpenRouter) are listed in the Providers sections below; their per-route speed, price, and limits are not published in the sources reviewed.

**Apps (not inference APIs):** Gemini Code Assist, Cursor, GitHub Copilot bundle the model. **Self-hosting:** No — Gemini weights are proprietary.

**Sources:** https://aistudio.google.com/docs/pricing ; https://aistudio.google.com/docs/latest-model ; https://ai.google.dev/gemini-api/docs/rate-limits ; https://artificialanalysis.ai/models/gemini-4-carbon ; https://artificialanalysis.ai/models/gemini-4-neon ; https://artificialanalysis.ai/models/gemini-helium (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## Gemini 4 Carbon / Neon — Google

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
