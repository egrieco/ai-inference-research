# Grok models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** xAI, acquired by SpaceX in Feb 2026 and rebranded **SpaceXAI** (July 2026); now "SpaceX Super Intelligence LLC" — a Nevada entity with principal place of business **Austin, Texas, United States**; offices in Palo Alto and London; Colossus compute in Memphis, Tennessee. **Note:** "xAI" naming in this document and older docs is historical. (Sources: https://en.wikipedia.org/wiki/SpaceXAI ; https://docs.grok.com)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| Grok API (first-party, console.x.ai) | *Reference, model-level:* AA end-to-end 66 tok/s (Grok 4.7) | Grok 4.7: $2 in / $6 out (cached $0.50); **context is 500K, not 1M**; long-context requests (≥200K tokens) bill **2×** | Tiered by cumulative spend — grok-4.7 Tier 0: 4 RPS / 50M TPM, scaling to Tier 4: 31 RPS / 100M TPM; ramp limits can also trigger HTTP 429 |

Other aggregator routes (OpenRouter) are listed in the Providers sections below; their per-route metrics are not published in the sources reviewed.

**Apps (not inference APIs):** X / macOS Grok and Cursor (Grok in its model pool) bundle the model. **Self-hosting:** No — Grok weights are proprietary; no customer self-hosting route exists.

**Sources:** https://docs.grok.com/developers/models/grok-4.7 ; https://docs.grok.com/developers/pricing ; https://docs.grok.com/developers/rate-limits ; https://artificialanalysis.ai/models/grok-4-7 (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## Grok 4.6 / 4.7 — xAI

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
