# Kimi models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** Beijing Moonshot AI Technology Co., Ltd. — Haidian District, Beijing, **China**. (Sources: https://en.wikipedia.org/wiki/Moonshot_AI ; https://www.kimi.com)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| Moonshot AI / Kimi API (first-party, platform.moonshot.cn) | *Reference, model-level:* AA end-to-end 34 tok/s max (K3.1 Pro); no public speed figure for K3.2 Flash | K3.1 Pro: $2 in / $10 out. K3.2 Flash (announced, **limited public availability**): $0.30 in / $1.20 out (cached $0.006) | Not published in the sources reviewed |

Other hosted routes (Fireworks — official hosting partner, Together, OpenRouter, NVIDIA NIM, SiliconFlow) are listed in the Providers sections below; their per-route metrics are not published in the sources reviewed. Fireworks' "~2× faster than the direct API on K2.x" figure is a vendor claim, not an independent measurement.

**Apps (not inference APIs):** Kimi app / Chat bundles the model. **Self-hosting:** Yes, per version — open weights on Hugging Face (Modified MIT for K2.x; custom license for K3 / K3.1 Pro); verify the license for the exact version on Hugging Face before relying on it.

**Sources:** https://www.kimi.com/en/blog/kimi-k3-2-flash ; https://artificialanalysis.ai/models/kimi-k3-1-pro ; https://artificialanalysis.ai/models/kimi-k3-2-flash (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## Kimi K3.1 Pro — Moonshot AI

**Best open-weight agentic coder.** Moonshot's Kimi line is built for tool use and agentic loops, which makes it a natural fit for Rust's compiler-driven workflow. Kimi K2.6 remains a phenomenal value ($4/1M output, ~$0.35 per solved task); the newer K3.1 Pro pushes quality to near-frontier levels while keeping open weights.

### Criteria
- **Intelligence: ★★★★☆.** Strong agentic reasoning and tool-calling; one of the few open models that genuinely competes with closed frontier models on long multi-step tasks.
- **Code quality: ★★★★☆.** Very good; makes solid idiomatic Rust and iterates well against compiler feedback.
- **Speed: ★★★★☆.** Fast — Kimi K2.6 measured ~85 tok/s on Fireworks. K3 is a 2.8T-parameter MoE (cluster-class), so smaller variants serve faster.
- **Efficiency: ★★★★★.** Excellent token economy; K2.6 at ~$0.35 per solved task is among the cheapest per-task figures anywhere.
- **Cost: ★★★★☆.** K3.1 Pro: **$10/1M** output. K2.6: **$4/1M** output (the sweet spot for cost-sensitive agentic work).

### Benchmark highlights
- **K3.1 Pro:** Vibe Coding Index **71.5** · Terminal-Bench 4 **63.6%** · Vibe Code Bench **71.5%** · **$10/1M** output · ~$3.29 per solved task.
- **K3 (July 2026):** SWE-bench (Vals) **93.4%** · vendor-reported 88.3% on Terminal-Bench 2.1 · $15/1M output · ~$0.81 per solved task.
- **K2.6:** SWE-bench (Vals) **76.2%** · **$4/1M** output · **~$0.35 per solved task** · ~85 tok/s.

### Providers
- **Moonshot AI API** (platform.moonshot.cn; Kimi app/Chat) — first-party.
- **Fireworks AI** — official hosting partner; ~2× faster than the direct API on K2.x.
- **Together AI** — hosts Kimi K2/K3.
- **OpenRouter** — aggregator access.
- **NVIDIA NIM** — enterprise deployment.
- **SiliconFlow** and other Chinese/global inference clouds.
- **Self-hosted** — open weights (Modified MIT for K2.x; custom license for K3) on Hugging Face; run with vLLM/SGLang.

### Best for
Agentic Rust work (autonomous fixing, multi-file edits, tool use), cost-sensitive frontier-quality teams, and anyone who wants open weights for a coding agent.

## Kimi K3.2 Flash — Moonshot AI

**Best for:** A strong candidate to test on hard agentic and terminal-coding tasks. “Kimi K3.2” refers to Kimi K3.2 Flash in this snapshot. Pricing was announced with limited public availability at the time of research.

### December 2026 comparison data
- **Pricing:** $0.30/1M input, $0.006/1M cached input, $1.20/1M output; AA 7:2:1 blended combined = **$0.184/1M**.
- **Speed/index/context:** no public speed figure; AA Intelligence Index v5.1 **43 max**; context **1.048M**; AA cost per index task **$1.54**.
- **Independent coding benchmarks:** Terminal-Bench 4.1 **57.1%**; FrontierCode-AA 2.0 **30.3%**.
- **AA output tokens per task:** **~277K**. Kimi's vendor warns about overexplaining/overthinking at Max.
- **Providers/sources:** https://www.kimi.com/en/blog/kimi-k3-2-flash and https://artificialanalysis.ai/models/kimi-k3-2-flash

---
