# AI Inference Research

A repo tracking AI inference research e.g. types of models, inference speed, and other advances.

## Favorite Models

### Mercury 3

Built by [Inception Labs](https://www.inceptionlabs.ai/), Mercury 3 is a textual diffusion model that represents the sweet spot between, speed, intelligence, and cost.

- Context window: 1M tokens
- Inference speed: ~1068 tokens per second (according to their own benchmarks)
- Input: $0.10 per 1M tokens
- Output: $0.35 per 1M tokens

It's difficult to compare it directly to other models as I haven't seen open or standard benchmarks. Though from using it extensively, the speed in excellent, behind only Cerebras and Taalas, and the intelligence seems about comparable to Anthropic's Sonnet 5.5.

### Celeris-1 Magnus

[Celeris-1 Magnus](https://celeris.ai/celeris-1-magnus) is another textual diffusion model. It's not quite as smart as Mercury 3, but it does support images and is very fast.

- Context window: 131,072 tokens
- Inference speed: ~305 tokens per second (per Celeris's specs; some coverage cites over 500)
- Input: $0.20 per 1M tokens
- Output: $0.70 per 1M tokens

One note about Celeris, they offer $5 free to test the model, but it expires rather quickly.

### Sonnet and Opus

I've found that for the way I use these inference providers, any version past Sonnet 5 works very well for most coding tasks.

#### Claude Sonnet 5.5

Built by [Anthropic](https://www.anthropic.com/), Sonnet 5.5 is the best combination of speed and intelligence in their lineup, aimed at well-scoped coding, agent, and enterprise workloads.

- Context window: 1M tokens
- Inference speed: Fast (Anthropic's comparative latency tier; they don't publish a tokens/sec figure — third-party tests estimate on the order of ~40 tokens/sec)
- Input: $2 per 1M tokens
- Output: $10 per 1M tokens

#### Claude Opus 5.5

Anthropic's flagship model for long-running agentic coding and knowledge work, such as multihour autonomous coding agents and large-scale refactoring.

- Context window: 1M tokens
- Inference speed: Moderate (Anthropic's comparative latency tier; noticeably slower than Sonnet)
- Input: $4 per 1M tokens
- Output: $20 per 1M tokens

From talking to friends using these tools, Opus is better for bigger tasks, though there isn't much difference between Opus and Fable/Mythos for creating software. They may actually be worse at coding, though Mythos is excellent at cyber security tasks.

Haiku 5.5 and later are usable, but tend to get stuck in loops rereading files unnecessarily. If told something to the effect of "Stop rereading the files and go ahead with the edits." they do tend to be able to do good work.

While the intelligence of the Anthropic models is excellent, the speed and cost are pretty terrible.

## High Speed Inference

Inference speed makes a dramatic difference in how models can be used and whether they can be used for "live" or exploratory agentic coding, rather than setting slower models on tasks over night.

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
