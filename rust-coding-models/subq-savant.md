# SubQ Savant 1.5 — Rust coding details

[← Back to the Rust coding models overview](README.md)

## SubQ Savant 1.5

**Best for:** **Huge-context** workloads such as whole-repository and multi-document analysis. Its independent coding results and vendor long-context result should be evaluated separately; retrieval performance is not proof of Rust coding quality.

### December 2026 comparison data
- **Standard pricing:** $0.10/1M input, $0.01/1M cached input, $0.50/1M output; AA 7:2:1 blended combined = **$0.077/1M**.
- **Temporary 50% launch discount:** $0.05/1M input, $0.005/1M cached input, $0.25/1M output; blended combined = **$0.0385/1M**. Treat this as temporary.
- **Speed/index/context:** 184 AA tokens/s or 80 OpenRouter tokens/s; AA Intelligence Index v5.1 **37**; context **4.19M**; AA cost per index task **$0.89**.
- **Independent coding benchmarks:** Terminal-Bench 4.1 **46.0%**; FrontierCode-AA 2.0 **31.9%**.
- **AA output tokens per task:** **~272K**.
- **Long context:** the vendor reports RULER **90.8% at 4M tokens**. This is a retrieval result, not a Rust coding proof.

### Providers and sources
- Vendor: https://subq.ai/subq-savant-1-5
- Artificial Analysis: https://artificialanalysis.ai/models/subq-savant-1-5
- OpenRouter: https://openrouter.ai/subquadratic/subq-savant-1.5

Speed figures are provider/effort dependent; AA end-to-end and OpenRouter p50 figures are not identical. Context generally means combined input + output.
