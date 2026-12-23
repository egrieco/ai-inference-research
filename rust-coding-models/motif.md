# Motif 3 — Rust coding details

[← Back to the Rust coding models overview](README.md)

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
