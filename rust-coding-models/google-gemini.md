# Google Gemini models — Rust coding details

[← Back to the Rust coding models overview](README.md)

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
