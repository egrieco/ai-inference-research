# SubQ Savant 1.5 — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** Subquadratic, Inc. (SubQ) — headquartered **San Francisco, California, United States**, with a workforce distributed across the **US, UK, and UAE**. (Sources: https://subq.ai/about ; https://www.linkedin.com/company/subquadratic-ai)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| SubQ API (first-party, subq.ai) | *Reference, model-level:* AA end-to-end 184 tok/s (Savant 1.5) | Standard: $0.10 in / $0.50 out (cached $0.01); **temporary 50% launch discount** until ~Dec 27, 2026: $0.05 in / $0.25 out (cached $0.005); 4.19M context | Vendor documents automatic credit-purchase tiers; current account limits and exact thresholds are shown in the vendor console/rate-limit documentation |
| OpenRouter (aggregator) | *Reference, via this route:* OpenRouter p50 80 tok/s for subquadratic/subq-savant-1.5 | Not published in the sources reviewed — OpenRouter retail pricing may differ from first-party list | Not published in the sources reviewed |

The vendor also names Vercel, Baseten, TrueFoundry, and Hopscotch as hosted routes (https://subq.ai/subq-savant-1-5); their per-route metrics are not published in the sources reviewed.

**Apps (not inference APIs):** OpenCode and Command Code bundle Savant as coding apps — they are app integrations, not hosted inference routes. **Self-hosting:** No — Savant weights are proprietary.

**Sources:** https://subq.ai/subq-savant-1-5 ; https://subq.ai/rate-limit-tiers ; https://openrouter.ai/subquadratic/subq-savant-1.5 ; https://artificialanalysis.ai/models/subq-savant-1-5 (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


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
