# High Speed Inference

Inference speed makes a dramatic difference in how models can be used and whether they can be used for "live" or exploratory agentic coding, rather than setting slower models on tasks over night.

## Technologies

We need to add a list of technologies that improve inference techniques like diffusion models, NCMs, EBRs, custom silicon, ASICs, etc.

## Providers

The two fastest providers are Cerebras and Taalas. Unfortunately, Cerebras currently provides only older models to developers. Hopefully they will expand their offerings in 2027. Taalas was acquired by AMD, and since their approach is to burn the model into an ASIC they will alwasy lag behind other providers. If they are able burn a model with at least the capabilities of Mercury 3/Sonnet 5.5/Opus 5.5 into a chip with 17k tokens per second or even half of that, I think that will be a killer product.

[High-Speed LLM Inference Providers](research/high-speed-llm-inference-providers.md)

### Fireworks AI

Built by [Fireworks AI](https://fireworks.ai/models), this is an ultra-fast GPU inference cloud serving frontier open-weight MoE models. Its generally available Ultra-fast tier streams DeepSeek V4.1 Flash on NVIDIA Blackwell GPUs without distillation or extra quantization.

- Context window: Varies by model
- Inference speed: Over 1,200 tokens per second (up to 1,500 in preview) on DeepSeek V4.1 Flash
- Input: $0.30 per 1M tokens
- Output: $1.20 per 1M tokens

### LithosAI

Built by [LithosAI](https://www.lithosai.com/pricing), this provider uses persistent megakernels and speculative decoding on standard GPUs to reach some of the highest Artificial Analysis speeds for open-weight models.

- Context window: Varies by model
- Inference speed: ~1,450 tokens per second on DeepSeek V4.1 Flash; ~1,540 on GLM-5.3-Flash; 717 on GLM-5.3
- Input: $0.15 per 1M tokens (Base); $0.35 (Ultra)
- Output: $0.60 per 1M tokens (Base); $1.40 (Ultra)

### Inco Platform

Built by [Inco AI](https://platform.inco.ai/models), the Inco Platform uses dflash2 optimization and NVFP4 precision to top Artificial Analysis provider speed leaderboards across Kimi K3, MiniMax M3, GLM 5.3, and GLM 5.3 Flash.

- Context window: Varies by model
- Inference speed: Community reports of ~900 tokens per second on DeepSeek V4.1 Flash
- Input: Not published
- Output: Not published

### Systalyze

Built by [Systalyze](https://www.systalyze.com/public-inference), an MIT CSAIL spinout, this provider offers real-time, stack-optimized inference serving for open-weight models.

- Context window: Varies by model
- Inference speed: 845.4 tokens per second on DeepSeek V4.1 Flash; 688.22 on GLM-5.3
- Input: $0.75 per 1M tokens (blended)
- Output: $0.75 per 1M tokens (blended)

### Morph

Built by [MorphLLM](https://www.morphllm.com/pricing), Morph offers speculative-decoding inference endpoints, including a very fast code-specific model and a gated open-weight model.

- Context window: Varies by model
- Inference speed: ~10,500 tokens per second on the fast-apply code model; 500 on DeepSeek V4.1 Flash Abliterated
- Input: $0.30 per 1M tokens
- Output: $1.20 per 1M tokens

### TT-QuietBox

Built by [Tenstorrent](https://tenstorrent.com/hardware/tt-quietbox), the TT-QuietBox is a self-hosted inference server powered by RISC-V/Tensix accelerators (Blackhole/Galaxy), letting you run high-speed open models on your own hardware or via Tenstorrent's Cloud Console.

- Context window: Varies by model served (e.g., gpt-oss-120b, MiniMax M3.1 Flash)
- Inference speed: Up to 5,300 tokens per second per user decode on gpt-oss-120b; 3,000 tok/s per user GSM8K average
- Input: N/A — self-hosted hardware, no per-token fees
- Output: N/A — self-hosted hardware, no per-token fees
