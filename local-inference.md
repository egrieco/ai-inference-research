# Local Inference

Local inference runs models on your own hardware for privacy, offline use, and control, with trade-offs in setup effort and hardware requirements.

## Rust-based

| Software | Pros | Cons |
| --- | --- | --- |
| [Mistral.rs](https://github.com/EricLBuehler/mistral.rs) | Rust engine with broad model, quantization, and multimodal support plus OpenAI- and Anthropic-compatible serving. | Its broad, fast-moving feature set adds configuration complexity. |
| [Ferrumox Fox](https://github.com/ferrumox/fox) | Rust server wrapping llama.cpp with OpenAI and Ollama APIs and cross-request shared-prefix KV-cache reuse for concurrent requests. | GGUF-only, and prebuilt binaries are Linux x86_64 only — other platforms need source builds. |
| [Inferrax](https://github.com/erfanzar/inferrax) | From-scratch Rust/Metal engine for Apple Silicon that reads MLX SafeTensors directly, with OpenAI/Anthropic serving and bounded MoE expert residency. | macOS Apple Silicon only, text-only, and supports only a few architectures. |
| [Candle](https://github.com/huggingface/candle) | Hugging Face's embeddable Rust ML framework with CPU/CUDA/Metal/WASM backends and multiple weight formats. | It is a library rather than a turnkey server. |

## Other options

| Software | Pros | Cons |
| --- | --- | --- |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | C/C++ GGUF inference with minimal-setup broad hardware support, a CLI, and an OpenAI-compatible server. | CLI and build configuration are less approachable than GUI/managed tools. |
| [Ollama](https://github.com/ollama/ollama) | Go server using llama.cpp and MLX backends with an easy model library and broad integrations. | Its abstraction limits low-level backend tuning. |
| [vLLM](https://docs.vllm.ai/) | Python serving engine with PagedAttention, continuous batching, prefix caching, broad Hugging Face model support, distributed parallelism, and OpenAI-compatible serving. | Heavyweight server-oriented setup is excessive for a simple desktop. |
| [LM Studio](https://lmstudio.ai/docs) | Proprietary desktop app for macOS/Windows/Linux with GGUF and Apple Silicon MLX runtimes, GUI model discovery/chat, headless mode, and local APIs. | Closed source, and its native REST API is still beta. |

*Checked December 23, 2026. Performance claims for newer projects are project-reported; benchmark them on your own models and hardware.*
