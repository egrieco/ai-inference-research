# INTELLECT-4 — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** Prime Intellect, Inc. — incorporated in **San Francisco, California, United States**; **German-founded** (Vincent Weißer and Johannes Hagemann) and trains models on globally distributed GPUs across three continents. (Sources: https://en.wikipedia.org/wiki/Prime_Intellect ; https://www.primeintellect.ai)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| Prime Intellect API (first-party, primeintellect.ai) | Not published in the sources reviewed (no AA end-to-end figure located) | INTELLECT-4: $0.10 in / $0.40 out (cached $0.01), per vendor blog | Not published in the sources reviewed |
| OpenRouter (aggregator) | *Reference, via this route:* OpenRouter p50 163 tok/s for prime-intellect/intellect-4 — the only published speed figure for this model | Not published in the sources reviewed — OpenRouter retail pricing may differ from first-party list | Not published in the sources reviewed |

**Apps (not inference APIs):** none specifically listed. **Self-hosting:** Not confirmed — the sources reviewed (vendor blog, OpenRouter listing) do not state a license for INTELLECT-4; do not assume open weights until verified on Hugging Face.

**Sources:** https://www.primeintellect.ai/blog/intellect-4 ; https://openrouter.ai/prime-intellect/intellect-4 (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## INTELLECT-4

**Best for:** Low-cost, long-running agentic workloads and open-weight experimentation. Include it in a bake-off because independent evidence is limited. Do not treat its vendor-only results as directly comparable to the independent Terminal-Bench 4.1/FrontierCode-AA 2.0 table.

### December 2026 comparison data
- **Pricing:** $0.10/1M input, $0.01/1M cached input, $0.40/1M output; AA 7:2:1 blended combined = **$0.067/1M**.
- **Speed/context:** 163 OpenRouter tokens/s; context **1.048M**.
- **AA Intelligence Index v5.1 and AA cost per index task:** unavailable.
- **Vendor-only benchmarks:** DeepSWE **58.0%**; Terminal-Bench 2.1 **81.0%**. INTELLECT's own RLM harness is not comparable to the independent coding table.
- **Long context:** INTELLECT compacts its own context in its harness. No comparable Rust-specific long-context winner is established.

### Providers and sources
- OpenRouter: https://openrouter.ai/prime-intellect/intellect-4
- Vendor blog: https://www.primeintellect.ai/blog/intellect-4

Speed figures are provider/effort dependent; context generally means combined input + output.
