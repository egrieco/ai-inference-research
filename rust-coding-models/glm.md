# GLM models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** Z.AI Co., Ltd. (Zhipu AI / Knowledge Atlas Technology) — Haidian District, Beijing, **China**; listed on HKEX (02513.HK). (Sources: https://zhipuai.cn/en/contact ; https://docs.z.ai)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| Z.ai API / BigModel (first-party) | *Reference, model-level:* AA end-to-end 102 tok/s (GLM 5.4) | GLM 5.4: $1.40 in / $4.40 out (cached $0.26). GLM-5.3: $4.40 out; GLM-5.3 Flash: $0.50 out (may still be sold at the same prices) | Concurrency-based (in-flight requests) per model; exact numbers shown per account at z.ai/manage-apikey/rate-limits (https://docs.z.ai/api-reference/rate-limit) |
| OpenRouter (aggregator) | *Reference, via this route:* OpenRouter p50 54 tok/s for z-ai/glm-5.4 | Not published in the sources reviewed — OpenRouter retail pricing may differ from first-party list | Not published in the sources reviewed |

Other aggregator routes (Fireworks, Together, SiliconFlow) are listed in the Providers sections below; their per-route metrics are not published in the sources reviewed.

**Apps (not inference APIs):** none specifically listed. **Self-hosting:** Version-dependent — earlier GLM variants were open-weight, but Artificial Analysis currently classifies **GLM 5.4 as proprietary** (weights not available); verify the license for any specific GLM version before planning around self-hosting.

**Sources:** https://docs.z.ai/guides/overview/pricing ; https://docs.z.ai/api-reference/rate-limit ; https://openrouter.ai/z-ai/glm-5.4 ; https://artificialanalysis.ai/models/glm-5-4 (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## GLM-5.3 — Z.ai (Zhipu)

**Best quality-to-cost ratio among open weights.** In independent evaluations (e.g., Faros' 211-task test), GLM-5.x models delivered the best quality per dollar on real engineering work, and GLM-5.3 posts a remarkable 95.4% on SWE-bench (Vals) — the highest open-weight SWE number on this list.

### Criteria
- **Intelligence: ★★★★☆.** Excellent; consistently near the top of open-weight agentic leaderboards.
- **Code quality: ★★★★☆.** Strong; good Rust output and solid tool use. Slightly less "polished" than Claude on very subtle idiom cases.
- **Speed: ★★★★☆.** The FLM-5.3 Flash variant is extremely fast and cheap.
- **Efficiency: ★★★★★.** **$0.36 per solved task** on GLM-5.3 (and $0.02 on the Flash tier) — exceptional token economy.
- **Cost: ★★★★★.** GLM-5.3: **$4.40/1M** output. GLM-5.3 Flash: **$0.50/1M** output, ~$0.02 per solved task. MIT-style open licensing for many variants.

### Benchmark highlights
- **GLM-5.3:** Vibe Coding Index **65.7** · SWE-bench (Vals) **95.4%** · Terminal-Bench 4 **38.9%** · **$4.40/1M** output · **$0.36 per solved task**.
- **GLM-5.3 Flash:** Terminal-Bench 4 **37.4%** · SWE-bench (Vals) **92.0%** (from the Flash card) · **$0.50/1M** output · **$0.02 per solved task**.
- **GLM-5.2:** SWE-bench (Vals) **82.8%** · $4.40/1M · $0.86 per solved task.

### Providers
- **Z.ai API** (z.ai / open.bigmodel.cn) — first-party (Zhipu's BigModel platform).
- **Fireworks AI** — hosted serving.
- **Together AI** — hosted serving.
- **OpenRouter** — aggregator access.
- **SiliconFlow** and other inference clouds.
- **Self-hosted** — GLM-5.x FP8/FP16 weights on Hugging Face; run with vLLM/SGLang (open weight, ideal for data-sensitive deployments).

### Best for
Cost-per-task-obsessed teams, long-context agentic work, open-weight enterprise deployment, and CI-integrated coding at scale.

---

## GLM 5.4 — Z.ai

**Best for:** Specific workloads that justify its premium after local evaluation. Its published price and benchmark results do not make it the default choice in this comparison; this is not a claim that it cannot perform well on a particular Rust workload.

### December 2026 comparison data
- **Pricing:** $1.40/1M input, $0.26/1M cached input, $4.40/1M output; AA 7:2:1 blended combined = **$0.902/1M**.
- **Speed/index/context:** 102 AA tokens/s or 54 direct OpenRouter tokens/s; AA Intelligence Index v5.1 **37 max / 27 low**; context **1.048M**; AA cost per index task **$6.62**.
- **Independent coding benchmarks:** Terminal-Bench 4.1 **46.5%**; FrontierCode-AA 2.0 **28.2%**.
- **Long-context caveat:** no suitable public above-50% coding curve was found for GLM; context generally means combined input + output, and speed figures are provider/effort dependent.
- **Sources:** https://docs.z.ai/guides/overview/pricing ; https://artificialanalysis.ai/models/glm-5-4 ; https://openrouter.ai/z-ai/glm-5.4
