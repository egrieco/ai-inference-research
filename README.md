# AI Inference Research

A repo tracking AI inference research e.g. types of models, inference speed, and other advances.

## Overview

Each section header below links to a file with more detail. A one sentence summary of each item is included below for convenience.

## News and Reviews

- [Simon Willison’s Weblog](https://simonwillison.net/)
- [ML News](https://mlnews.fyi/): Like [Hacker News](https://news.ycombinator.com/) but specifically for ML things.
- [Artificial Analysis](https://artificialanalysis.ai/)
- [LLM Reference](https://www.llmreference.com/)
- [LLM Rankings by OpenRouter](https://openrouter.ai/rankings)

## Local Inference

Local inference runs models on your own hardware for privacy, offline use, and control, with trade-offs in setup effort and hardware requirements.

### Rust-based

| Software | Pros | Cons |
| --- | --- | --- |
| [Mistral.rs](https://github.com/EricLBuehler/mistral.rs) | Rust engine with broad model, quantization, and multimodal support plus OpenAI- and Anthropic-compatible serving. | Its broad, fast-moving feature set adds configuration complexity. |
| [Ferrumox Fox](https://github.com/ferrumox/fox) | Rust server wrapping llama.cpp with OpenAI and Ollama APIs and cross-request shared-prefix KV-cache reuse for concurrent requests. | GGUF-only, and prebuilt binaries are Linux x86_64 only — other platforms need source builds. |
| [Inferrax](https://github.com/erfanzar/inferrax) | From-scratch Rust/Metal engine for Apple Silicon that reads MLX SafeTensors directly, with OpenAI/Anthropic serving and bounded MoE expert residency. | macOS Apple Silicon only, text-only, and supports only a few architectures. |
| [Candle](https://github.com/huggingface/candle) | Hugging Face's embeddable Rust ML framework with CPU/CUDA/Metal/WASM backends and multiple weight formats. | It is a library rather than a turnkey server. |

### Other options

| Software | Pros | Cons |
| --- | --- | --- |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | C/C++ GGUF inference with minimal-setup broad hardware support, a CLI, and an OpenAI-compatible server. | CLI and build configuration are less approachable than GUI/managed tools. |
| [Ollama](https://github.com/ollama/ollama) | Go server using llama.cpp and MLX backends with an easy model library and broad integrations. | Its abstraction limits low-level backend tuning. |
| [vLLM](https://docs.vllm.ai/) | Python serving engine with PagedAttention, continuous batching, prefix caching, broad Hugging Face model support, distributed parallelism, and OpenAI-compatible serving. | Heavyweight server-oriented setup is excessive for a simple desktop. |
| [LM Studio](https://lmstudio.ai/docs) | Proprietary desktop app for macOS/Windows/Linux with GGUF and Apple Silicon MLX runtimes, GUI model discovery/chat, headless mode, and local APIs. | Closed source, and its native REST API is still beta. |

*Checked December 23, 2026. Performance claims for newer projects are project-reported; benchmark them on your own models and hardware.*

## [Favorite Models](favorite-models.md)

- [Mistral 5 Flash](https://mistral.ai/news/mistral-5/) — An open-weight agentic coding model balancing frontier intelligence, speed, and cost.
- [Mistral 5 Nano](https://mistral.ai/news/mistral-5/) — A compact open-weight model for high-volume, latency- and cost-sensitive workloads.
- [Mercury 3](https://www.inceptionlabs.ai/) — A fast, cost-effective textual diffusion model from Inception Labs.
- [Celeris-1 Magnus](https://celeris.ai/celeris-1-magnus) — A fast textual diffusion model with image support.
- [Claude Sonnet 5.5](https://www.anthropic.com/) — Anthropic’s balance of speed, intelligence, and price for coding and agent workloads.
- [Claude Opus 5.5](https://www.anthropic.com/) — Anthropic’s flagship model for long-running agentic coding and knowledge work.

## [High-Speed Inference](high-speed-inference.md)

- [Cerebras](https://www.cerebras.ai/) — Very high-speed inference with a currently limited model selection.
- [Taalas](https://taalas.com/) — Extremely fast model-hardwired ASIC inference, now part of AMD.
- [Fireworks AI](https://fireworks.ai/models) — Ultra-fast GPU hosting for frontier open-weight models.
- [LithosAI](https://www.lithosai.com/pricing) — High-speed open-weight inference using persistent megakernels and speculative decoding.
- [Inco Platform](https://platform.inco.ai/models) — Optimized inference for models including Kimi, MiniMax, and GLM.
- [Systalyze](https://www.systalyze.com/public-inference) — Real-time, stack-optimized inference from an MIT CSAIL spinout.
- [Morph](https://www.morphllm.com/pricing) — Speculative-decoding endpoints, including a fast code-specific model.
- [TT-QuietBox](https://tenstorrent.com/hardware/tt-quietbox) — Self-hosted inference powered by Tenstorrent RISC-V/Tensix accelerators.

## [Rust Coding Models](rust-coding-models/README.md)

- [Claude Opus 5.5](https://www.anthropic.com/) — Strong agentic planning and idiomatic code for difficult Rust work.
- [GPT-6.3 Astra](https://platform.openai.com/) — A leading terminal and agentic coding model.
- [Gemini 4 Carbon](https://ai.google.dev/) — Premium frontier quality with a very large context window.
- [Gemini 4 Neon](https://ai.google.dev/) — Near-frontier quality at a lower price than Carbon.
- [Claude Sonnet 5.5](https://www.anthropic.com/) — A frontier price-performance option for everyday Rust development.
- [DeepSeek V4.1 Flash](https://platform.deepseek.com/) — Low-cost, open-weight coding with strong algorithmic performance.
- [DeepSeek V4 Pro](https://platform.deepseek.com/) — Open-weight algorithm and competitive-programming strength.
- [Mistral 5 Flash](https://mistral.ai/) — An open-weight agentic coding model with a small active footprint.
- [Kimi K3.1 Pro](https://platform.moonshot.cn/) — Open-weight agentic and tool-use capabilities.
- [Qwen4 Max](https://qwen.ai/) — Low-cost coding with a large context window.
- [Qwen3.8](https://qwen.ai/) — Strong Rust support, including a practical local 27B option.
- [GLM-5.3](https://z.ai/) — High quality per dollar among open-weight models.
- [Grok 4.6](https://x.ai/api) — Elite reasoning for mathematical and algorithmic Rust.
- [Grok 4.7](https://x.ai/api) — A newer xAI reasoning model for algorithm-heavy work.
- [Mistral Large 4](https://mistral.ai/) — Fast, inexpensive, open-weight everyday coding.
- [Mistral 5 Nano](https://mistral.ai/) — A compact open-weight model designed for a single GPU.

## [Semantic Search APIs](semantic-search-apis.md)

- [Octen](https://octen.ai/) — Low prices, strong quality, and a broad search and extraction toolset.
- [Keenable](https://keenable.ai/) — Strong quality with a generous recurring free allowance.
- [Exa](https://exa.ai/) — An established search platform with a broad product ecosystem.
- [Epochal](https://epochal.com/) — Live and time-gated search for reproducible research and backtesting.
- [Parallel](https://parallel.ai/) — Inexpensive fast search and a wide agent-oriented toolset.

## [High-Speed LLM Inference Provider Research](research/high-speed-llm-inference-providers.md)

- [Inception](https://www.inceptionlabs.ai/) — Developer of the Mercury textual diffusion models.
- [Celeris](https://celeris.ai/) — Developer of fast diffusion and non-autoregressive models.
- [Cerebras](https://www.cerebras.ai/) — Custom-silicon inference with very high token throughput.
- [Taalas](https://taalas.com/) — Model-hardwired ASIC inference, now part of AMD.
- [Fireworks AI](https://fireworks.ai/) — Ultra-fast GPU inference for open-weight MoE models.
- [LithosAI](https://www.lithosai.com/) — Persistent megakernels and speculative decoding on standard GPUs.
- [Inco AI](https://www.inco.ai/) — Optimized inference using dflash2 and NVFP4 precision.
- [Systalyze](https://www.systalyze.com/) — Real-time, stack-optimized serving from an MIT CSAIL spinout.
- [Baseten](https://www.baseten.co/) — Open-weight APIs optimized with NVFP4 and speculative decoding.
- [Parasail](https://parasail.io/) — Inference accelerated by NVIDIA GPUs and d-Matrix Corsair hardware.
- [Makora](https://app.makora.com/) — Latency-optimized endpoints using generated GPU kernels and speculative decoding.
- [Inworld AI](https://inworld.ai/) — Custom attention kernels and cache-aware model serving.
- [Morph](https://www.morphllm.com/) — Speculative-decoding endpoints, including a fast code-specific model.
- [FriendliAI](https://www.friendli.ai/) — Serverless open-weight APIs with continuous batching and speculative decoding.
- [Together AI](https://together.ai/) — Serverless, dedicated, and batch hosting for open models.
- [Nebius Token Factory](https://tokenfactory.nebius.com/) — A managed API for open models.
- [DeepInfra](https://deepinfra.com/) — Cost-focused serverless hosting for open models.
- [SiliconFlow](https://siliconflow.com/) — Hosted inference across a large catalog of open models.
- [Novita AI](https://novita.ai/) — Budget-focused hosting for models from DeepSeek, Z.ai, and Qwen.
- [Multiverse Computing](https://multiversecomputing.com/) — Compressed, cost-optimized open models through CompactifAI.
- [Wafer](https://www.wafer.ai/) — Adaptive serving that tunes inference stacks for each workload.
- [Applied Compute](https://www.appliedcompute.com/) — Dedicated single-tenant inference on customized open-weight models.
- [fal](https://fal.ai/) — A media inference cloud that also serves speed-modified LLM endpoints.
- [Modal](https://modal.com/) — Serverless GPUs with shared model APIs and custom deployments.
- [Groq](https://groq.com/) — Custom LPU silicon for low-latency cloud inference.
- [SambaNova](https://sambanova.ai/) — Reconfigurable dataflow accelerators for large open models.
- [Tenstorrent](https://tenstorrent.com/) — RISC-V/Tensix accelerator hardware and cloud inference.
- [Etched](https://etched.com/) — Transformer-only ASIC systems for high-speed inference.
- [Positron](https://positron.ai/) — Memory-first inference silicon for infrastructure deployments.
- [Google DiffusionGemma](https://ai.google.dev/gemma) — Open-weight diffusion models for fast local inference.
- [OpenAI](https://platform.openai.com/) — Frontier models with Fast and Ultrafast serving tiers.
- [Google Gemini API](https://aistudio.google.com/) — Gemini models with several speed- and price-optimized tiers.
- [Anthropic](https://console.anthropic.com/) — Frontier Claude models with fast and budget tiers.
- [Meta AI](https://dev.meta.ai/) — Muse models available through Meta’s first-party API.
- [xAI](https://x.ai/api) — Grok models with standard and priority processing tiers.
- [DeepSeek](https://platform.deepseek.com/) — First-party access to DeepSeek’s open-weight model family.
- [Reflection AI](https://reflection.ai/) — Developer of the open-weight Beam coding and agentic model.
- [OpenRouter](https://openrouter.ai/) — A unified API for routing across inference providers.
- [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) — Unified routing across frontier and open models.
- [Cloudflare Workers AI](https://workers.cloudflare.com/solutions/ai) — Serverless edge inference and multi-provider routing.
