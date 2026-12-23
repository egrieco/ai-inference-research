# MiniMax M4 — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** MiniMax Group Inc. — **legal incorporation in the Cayman Islands** (listed parent), while its **headquarters and principal place of business are in Shanghai, China**. Both facts are recorded; the README country cell reads "Cayman Islands / China". (Sources: https://ir.minimax.io/corporate-information/company-profile ; https://platform.minimax.io)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| MiniMax platform API — standard (first-party, platform.minimax.io) | *Reference, model-level:* AA end-to-end 90 tok/s (M4) | M4: $0.80 in / $3.10 out (cached $0.05). **Highspeed tier (M4-Highspeed): $1.60 in / $6.20 out — 2× standard** | 200 RPM / 10,000,000 TPM for MiniMax-M4 (and M4-Highspeed, US Hosting) per https://platform.minimax.io/docs/guides/rate-limits |
| MiniMax US partner hosting (first-party, api-us.minimax.io, pay-as-you-go only) | Not published in the sources reviewed | M4: $1.20 in / $4.65 out (cached $0.075); M4-Highspeed: $2.40 in / $9.30 out — higher than standard first-party list | 200 RPM / 10,000,000 TPM, shared with the other M4 routes |
| OpenRouter (aggregator) | *Reference, via this route:* OpenRouter p50 79–121 tok/s for minimax/minimax-m4 | Not published in the sources reviewed — OpenRouter retail pricing may differ from first-party list | Not published in the sources reviewed |

**Apps (not inference APIs):** none specifically listed (e.g., MiniMax Code bundles the model). **Self-hosting:** No — M4 weights are proprietary.

**Sources:** https://platform.minimax.io/docs/pricing/overview ; https://platform.minimax.io/docs/guides/rate-limits ; https://openrouter.ai/minimax/minimax-m4 ; https://artificialanalysis.ai/models/minimax-m4 (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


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
