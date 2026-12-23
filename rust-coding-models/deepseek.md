# DeepSeek models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## DeepSeek V4.1 Flash / V4 Pro — DeepSeek

**The open-weight value king, and the Rust-algorithm champion.** DeepSeek is the strongest open-weights lab, and the V4 line is startlingly good for the price. **V4.1 Flash** is the cheapest capable frontier-class model on this list ($0.50/1M output) and the **V4 Pro** is the global #1 on algorithm/competitive benchmarks (LiveCodeBench 96.4% on the Vals board) — which is exactly the kind of reasoning Rust data-structure and systems work demands. Both are MIT-licensed and self-hostable.

### Criteria
- **Intelligence: ★★★★☆.** Frontier-tier for open weights. V4 Pro's LiveCodeBench score (96.4%) beats every closed model on algorithm-heavy work.
- **Code quality: ★★★★☆.** Very strong; the best open-weights Rust output, especially for algorithms, data structures, and systems code. Occasionally less polished than Anthropic on idiom cleanliness.
- **Speed: ★★★★☆.** V4.1 Flash is fast (a "Flash" tier); V4 Pro is slower (~38 tok/s on the direct API), but runs anywhere you can host it.
- **Efficiency: ★★★★★.** Outstanding token economy — V4 Pro at **$0.10 per solved LiveBench task** is the cheapest per-task figure on the entire board.
- **Cost: ★★★★★.** V4.1 Flash: **$0.50/1M output** (off-peak even lower). V4 Pro: $3.96/1M output. Both MIT. Nothing else at this price comes close.

### Benchmark highlights
- **V4.1 Flash (1214):** Vibe Coding Index **71.0** · Vibe Code Bench **72.9%** · LiveBench **67.3%** · **$0.50/1M** output · ~$0.44 per solved task. Vendor reports 90.6% on Terminal-Bench 2.1 (independent Vals measurement: 74.5%).
- **V4 Pro (0813):** SWE-bench (Vals) **96.4%** · LiveCodeBench **96.4%** · **$3.96/1M** output · **~$0.10 per solved task** · MIT · 1.6T-parameter MoE (49B active).

### Providers
- **DeepSeek API** (platform.deepseek.com) — first-party.
- **Fireworks AI** — fast hosted serving.
- **Together AI** — hosted serving.
- **OpenRouter** — aggregator access.
- **NVIDIA NIM** — enterprise deployment.
- **SiliconFlow, Novita, Hyperbolic**, and other inference clouds.
- **Self-hosted** — open weights on Hugging Face; run with vLLM, SGLang, Ollama, or llama.cpp (full data control, offline).

### Best for
Budget-sensitive teams, self-hosting / data sovereignty, algorithmic and data-structure Rust, competitive programming, and high-volume CI-integrated coding.

---

## DeepSeek V4.1 Flash 1214 — December 2026 comparison

This section adds data for the V4.1 Flash 1214 checkpoint; it does not replace the original V4.1 Flash/V4 Pro details above, whose figures may use different sources and harnesses. Off-peak and peak prices are separate.

### Pricing
- **Off-peak:** $0.15/1M input, $0.003/1M cached input, $0.60/1M output; AA 7:2:1 blended combined = **$0.092/1M**.
- **Peak:** $0.30/1M input, $0.006/1M cached input, $1.20/1M output; AA 7:2:1 blended combined = **$0.184/1M**.

### Speed, index, context, and task cost
- **Speed:** 223 AA tokens/s or 156 direct OpenRouter tokens/s.
- **AA Intelligence Index v5.1:** 38 max / 36 high.
- **Context:** 1.048M tokens; generally combined input + output.
- **AA cost per index task:** $0.97.
- **AA output tokens per task:** ~235K.

### Independent coding benchmarks and long-context caveat
- Terminal-Bench 4.1: **53.0%**; FrontierCode-AA 2.0: **28.4%**.
- No suitable public above-50% coding curve was found for DeepSeek; do not infer a universal 50% context cliff or a Rust-specific winner.

### Best for and providers
The practical recommendation identifies DeepSeek as the **value/speed choice**. Sources: https://api-docs.deepseek.com/quick_start/pricing/ ; https://artificialanalysis.ai/models/deepseek-v4-1-flash ; https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214
