# Motif 3 — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** Motif Technologies — **South Korea**. (Sources: https://www.motiftech.io ; https://openrouter.ai/motif-technologies/motif-3)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| OpenRouter → KT (aggregator route; OpenRouter reports provider **KT** forwarding every request — **there is no first-party Motif API**) | *Reference, via this route:* OpenRouter p50 ~64–65 tok/s via KT | $0.30 in / $1.20 out (cached $0.06) via OpenRouter/KT — there is no first-party price | Not published in the sources reviewed |

**Apps (not inference APIs):** none specifically listed. **Self-hosting:** Not confirmed — the sources reviewed do not state a verified license for Motif 3; do not assume open weights until verified on Hugging Face.

**Sources:** https://openrouter.ai/motif-technologies/motif-3 ; https://openrouter.ai/provider/kt ; https://artificialanalysis.ai/models/motif-3 (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## Motif 3

**Best for:** Open-weight experimentation and workloads that fit its 262K context. Its published results do not make it the default choice in this comparison, and its different-harness results should not be substituted into the Terminal-Bench 4.1 table.

### December 2026 comparison data
- **Pricing:** $0.30/1M input, $0.06/1M cached input, $1.20/1M output; AA 7:2:1 blended combined = **$0.222/1M**. Pricing is available through **OpenRouter/KT, not first-party**.
- **Speed/index/context:** 65 OpenRouter tokens/s; no current AA Intelligence Index; context **262K**; AA cost per index task unavailable.
- **Reported benchmarks:** AA Terminal-Bench 2.1 **74.9%**; SciCode **42.2%**; AA-LCR **76.0%**. Do **not** compare Terminal-Bench 2.1 directly with Terminal-Bench 4.1.
- **Long context:** AA-LCR 76.0% is the available result; no comparable Rust-specific winner is established.

### Providers and sources
- OpenRouter: https://openrouter.ai/motif-technologies/motif-3
- Artificial Analysis: https://artificialanalysis.ai/models/motif-3

Speed figures are provider/effort dependent; context generally means combined input + output.
