# INTELLECT-4 — Rust coding details

[← Back to the Rust coding models overview](README.md)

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
