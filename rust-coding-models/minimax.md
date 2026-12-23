# MiniMax M4 — Rust coding details

[← Back to the Rust coding models overview](README.md)

## MiniMax M4

**Best for:** Testing on hard repository and agentic tasks alongside Kimi. Its benchmark scores do not establish universal Rust superiority.

### December 2026 comparison data
- **Pricing:** $0.80/1M input, $0.05/1M cached input, $3.10/1M output; AA 7:2:1 blended combined = **$0.505/1M**.
- **Speed/index/context:** 90 AA tokens/s or 79–121 OpenRouter tokens/s; AA Intelligence Index v5.1 **43 max / 37 low**; context **1M**; AA cost per index task **$1.91**.
- **Independent coding benchmarks:** Terminal-Bench 4.1 **56.1%**; FrontierCode-AA 2.0 **32.9%**.
- **AA output tokens per task:** **~174K**.
- **Long-context caveat:** no suitable public above-50% coding curve was found for MiniMax; context generally means combined input + output.

### Providers and sources
- Pricing: https://platform.minimax.io/docs/pricing/overview
- Artificial Analysis: https://artificialanalysis.ai/models/minimax-m4
- OpenRouter: https://openrouter.ai/minimax/minimax-m4

Speed figures are provider/effort dependent; AA end-to-end and OpenRouter p50 figures are not identical.
