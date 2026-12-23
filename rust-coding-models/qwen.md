# Qwen models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Qwen4 Max / Qwen3.8 — Alibaba (Qwen)

**Cheap, huge context, and the best local option.** Qwen's coding line (including the popular Qwen3-Coder family) is strong, cheap, and Apache-2.0 licensed. **Qwen3.8-27B** is the best Rust model you can run on a single 24 GB GPU — ideal for local, private, offline Rust work.

### Criteria
- **Intelligence: ★★★★☆.** Strong for the price; excellent at Rust code generation and structure. Qwen3.8 Max scores 85.6% on SWE-bench (Vals).
- **Code quality: ★★★★☆.** Good idiomatic Rust; Qwen models are among the best open options for Rust-specific idioms (and the Qwen-2.5-Coder base powers several Rust-specialized fine-tunes).
- **Speed: ★★★★☆.** Flash variants are fast; the 27B local model is serviceable on a 24 GB GPU (~15–20 tok/s).
- **Efficiency: ★★★★☆.** Good token economy; $1.26 per solved task on Qwen3.8 Max.
- **Cost: ★★★★★.** Qwen4 Max ~**$4.28/1M** output; Qwen3.8 Max $6/1M; local Qwen3.8-27B is **free to self-host** (or $2.55/1M on API). Apache 2.0.

### Benchmark highlights
- **Qwen4 Max:** Vibe Coding Index **65.3** · Terminal-Bench 4 **48.5%** · Vibe Code Bench **74.0%** · ~$4.28/1M output.
- **Qwen3.8 Max (0902):** SWE-bench (Vals) **85.6%** · $6/1M output · $1.32 per solved task.
- **Qwen3.8-27B (local):** SWE-bench (Vals) **86.0%** · Terminal-Bench 2.1 **73.0%** · 262K-token native context (extensible to 1M) · ~16.5 GB at Q4 quantization.

### Providers
- **Alibaba Cloud Model Studio / DashScope API** — first-party.
- **Together AI** — hosted serving.
- **Fireworks AI** — hosted serving.
- **OpenRouter** — aggregator access.
- **Groq / Cerebras** — ultra-fast inference on Qwen models (e.g., Qwen3-Coder-480B on Cerebras).
- **SiliconFlow, Novita**, and other inference clouds.
- **Self-hosted / local** — Apache 2.0 weights on Hugging Face; run the 27B on a 24 GB GPU via Ollama/llama.cpp, or the larger MoE models with vLLM.

### Best for
Local/offline Rust development, budget teams, high-context workloads (huge crates), and anyone who wants Apache-2.0 freedom to fine-tune or deploy anywhere.

---
