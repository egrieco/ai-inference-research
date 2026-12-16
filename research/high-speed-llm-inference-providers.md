## User

What are the highest speed inference providers, similar to:

* [Inception](https://www.inceptionlabs.ai/): Their Mercury 3 model is the sweet spot in terms of Speed, Price, and Intelligence.
* [Celeris](https://celeris.ai/): Their Magnus model is similar to Mercury 3, but not quite as smart.
* [Cerebras](https://www.cerebras.ai/): Very high speed, but the models currently available to developers aren't very smart.
* [Taalas](https://taalas.com/): Extremely high speed, but the demo model is very out of date.

Ideally, I'm looking for providers that have models that are similar to or better than Mercury 3 on Speed, Price, and Intelligence.

## Model

As a baseline, [Inception](https://www.inceptionlabs.ai/)'s Mercury 3 claims 1,068 tok/s on NVIDIA GPUs, 1M context, $0.20/$0.70 per 1M tokens list pricing ($0.10/$0.35 launch discount), and intelligence competing with GPT-6 Luna and Claude Haiku 5.5. Notably, Inception announced it is winding down the Mercury API on December 28, 2026.

The closest matches—and often upgrades—on **Speed + Price + Intelligence** are ultra-fast GPU inference clouds running frontier open-weight MoE models (like DeepSeek V4.1 Flash and GLM-5.3-Flash) with custom kernels and speculative decoding, alongside custom-silicon clouds and frontier "Fast/Ultrafast" tiers.

### Ultra-Fast GPU Inference Clouds (Closest to Mercury 3'S Speed/Price/Intelligence Sweet Spot)

* **[Fireworks AI](https://fireworks.ai/)**: Its generally available Ultra-fast tier streams DeepSeek V4.1 Flash 1017 on NVIDIA Blackwell GPUs at over 1,200 tok/s (up to 1,500 tok/s in preview) without distillation or extra quantization, alongside $0.30/$1.20 standard rates.
* **[LithosAI](https://www.lithosai.com/)**: Uses persistent megakernels and speculative decoding on standard GPUs to reach Artificial Analysis speeds of ~1,450 tok/s on DeepSeek V4.1 Flash ($0.15/$0.60 Base, $0.35/$1.40 Ultra), ~1,540 tok/s on GLM-5.3-Flash, and 717 tok/s on GLM-5.3.
* **[Inco AI](https://www.inco.ai/)**: Uses dflash2 optimization and NVFP4 precision to top Artificial Analysis provider speed leaderboards across Kimi K3, MiniMax M3, GLM 5.3, and GLM 5.3 Flash (with community reports of ~900 tok/s on DeepSeek V4.1 Flash).
* **[Systalyze](https://www.systalyze.com/)**: MIT CSAIL spinout offering real-time stack-optimized serving measured at 845.4 tok/s on DeepSeek V4.1 Flash ($0.75 blended/1M) and 688.22 tok/s on GLM-5.3.
* **[Baseten](https://www.baseten.co/)**: Serves NVFP4/speculative-decoded open-weight APIs—posting 601 tok/s on GLM-5.2, the lowest p99 latency (3.23s) in a 10-provider GLM 5.3 Flash benchmark, and $0.10/$0.50 on gpt-oss-120b.
* **[Parasail](https://parasail.io/)**: Pairs NVIDIA Hopper/Blackwell GPUs with d-Matrix Corsair accelerators to deliver ~500 tok/s in Fast mode on select models and 217.44 tok/s on GLM-5.3.
* **[Makora](https://app.makora.com)**: Provides single-user-latency-optimized endpoints for DeepSeek V4 Pro/Flash, Kimi K2.6, GPT-OSS-120B, and Gemma 4 using agent-generated GPU kernels and speculative decoding.
* **[Inworld AI](https://inworld.ai/)**: Runs custom attention kernels and cache-aware serving for Gemma 4, GLM, DeepSeek, MiMo, and Meta Muse models, claiming up to 7.8x faster time-to-first-token than the OpenRouter median.
* **[Morph](https://www.morphllm.com/)**: Offers ~10,500 tok/s on its speculative-decoding fast-apply code model and 500 tok/s on gated DeepSeek V4.1 Flash Abliterated at $0.30/$1.20 per 1M tokens.
* **[FriendliAI](https://www.friendli.ai/)**: Combines continuous batching and speculative decoding for open-weight serverless APIs including GLM-5.3-Flash ($0.15/$0.50), GLM-5.3, and Gemma 4 31B ($0.14/$0.40).
* **[Together AI](https://together.ai/)**: Hosts a broad open-model serverless API (DeepSeek V4.1 Flash, GLM 5.3, Kimi K3, gpt-oss-120b at $0.15/$0.60) alongside dedicated clusters and batch tiers.
* **[Nebius Token Factory](https://tokenfactory.nebius.com/)**: Managed open-model API measured at 391.09 tok/s on DeepSeek V4.1 Flash and 693 ms median TTFT across its model catalog.
* **[DeepInfra](https://deepinfra.com/)**: Cost-leading serverless host pricing DeepSeek V4.1 Flash at $0.20 blended per 1M tokens and Llama 3.3 70B Turbo at $0.10/$0.32.
* **[SiliconFlow](https://siliconflow.com)**: Serves 170+ models (including DeepSeek, GLM, Kimi, and Qwen) at over 1.1 trillion daily tokens, listing DeepSeek V4.1 Flash at $0.38 blended per 1M tokens.
* **[Novita AI](https://novita.ai/)**: Budget-focused inference provider measured at 213 tok/s on recent models and hosting DeepSeek V4.1 Flash, GLM 5.3, and Qwen 3.8.
* **[Multiverse Computing](https://multiversecomputing.com)**: Its CompactifAI API delivers compressed, cost-optimized open models such as GLM-5.3 at 214.63 tok/s and $0.42 blended per 1M tokens.
* **[Wafer](https://www.wafer.ai/)**: Adaptive serving platform continuously tuning inference stacks per workload, listed at $0.38 blended per 1M tokens on DeepSeek V4.1 Flash.
* **[Applied Compute](https://www.appliedcompute.com)**: Provides dedicated, single-tenant inference (AC2) serving over 1 trillion tokens per day on customized open-weight models.
* **[fal](https://fal.ai)**: Primarily a media inference cloud that also serves speed-modified LLM endpoints such as MiniMax H3.
* **[Modal](https://modal.com)**: Serverless per-second GPU platform offering shared Model APIs (DeepSeek V4.1 Flash, GLM 5.3, Kimi K3.1 Pro) alongside custom vLLM/SGLang deployments.

### Custom Silicon & Hardware-Accelerated Clouds (Peers to Cerebras & Taalas)

* **[Groq](https://groq.com/)**: Runs custom LPU SRAM silicon via GroqCloud (continuing after licensing LPU tech to NVIDIA), delivering ~500 tok/s on gpt-oss-120b ($0.33/$0.71) and 450–1,000 tok/s across its catalog including Qwen 3.8-27B.
* **[SambaNova](https://sambanova.ai/)**: Runs Reconfigurable Dataflow Units (SN40L/SN50) on SambaCloud for larger open models, delivering >200 tok/s on GLM-5.3, ~400–435 tok/s on MiniMax M2.7 (~800 tok/s on SN50), and $0.22/$0.59 on gpt-oss-120b.
* **[Tenstorrent](https://tenstorrent.com/)**: Offers RISC-V/Tensix accelerators (Blackhole/Galaxy) and a Cloud Console, hitting up to 5,300 tok/s/user decode on gpt-oss-120b (3,000 tok/s/user GSM8K average) and running MiniMax M3.1 Flash.
* **[Cerebras](https://cloud.cerebras.ai/)**: Serves gpt-oss-120b (~3,000 tok/s, $0.35/$0.75) and Qwen 3.8 27B (~1,850 tok/s, $0.99/$1.49) publicly, plus Kimi 3.1 (up to 2,000 tok/s), GLM 5.1, and MiniMax M2.5 on dedicated capacity—and powers OpenAI's Ultrafast tier.
* **[Etched](https://etched.com/)**: Manufactures the transformer-only Sohu ASIC shipping production racks in 2026 for high-speed transformer inference.
* **[Positron](https://positron.ai/)**: Builds memory-first inference silicon systems deployed inside infrastructure such as Oracle and Jump Trading.
* *(Note on [Taalas](https://taalas.com/): AMD completed its acquisition of Taalas on November 17, 2026 to integrate its model-hardwired silicon into AMD's Instinct roadmap.)*

### Diffusion & Non-Autoregressive Model Labs (Peers to Inception & Celeris)

* **[Celeris](https://celeris.ai/)**: Beyond Magnus (derived from Qwen 3.8-27B for agentic tool loops at $0.20/$0.70), Celeris-1 targets pure speed at 1,440–2,038 tok/s and ~0.55s TTFT.
* **[Google DiffusionGemma / Gemini Diffusion](https://ai.google.dev/gemma)**: Google DeepMind's waitlist-only Gemini Diffusion demo hit 1,479 tok/s, while its open-weights Apache 2.0 sibling DiffusionGemma (26B A4B MoE) reaches 1,000+ tok/s on a single H100 for self-hosting.

### Frontier & First-Party Labs with Speed-Tuned Models or Fast Tiers

* **[OpenAI](https://platform.openai.com)**: Offers **GPT-6 Luna** ($0.10/$0.50) in Mercury 3's price/quality bracket, plus **Fast mode** (2.5x speed) and Cerebras-backed **Ultrafast mode** on GPT-6.2 Astra, GPT-6.2 Sol, GPT-6 Astra, and GPT-6.1 Sol at 3x–6x standard pricing.
* **[Google Gemini API](https://aistudio.google.com)**: Offers **Gemini 3.8 Flash** (~302 tok/s, $0.75/1M input), **Gemini 3.5 Flash-Lite** (~409 tok/s, $0.30/$2.50), and **Gemini 4 Hydrogen** (127 tok/s, $1.50/$7.50, AA Index 51–54).
* **[Anthropic](https://console.anthropic.com)**: Offers **Claude Haiku 5.5** ($0.10/1M input, 1M context) as a fast budget tier, plus **Fast mode** (up to 2.5x speed at 2x price) for **Claude Fable 5.2** ($16/$80) and **Claude Opus 5.5**.
* **[Meta AI (Meta Model API)](https://dev.meta.ai)**: Offers **Muse Ember** ($0.10/$0.50, ~323 tok/s)—tying Claude Haiku 5.5 on the Artificial Analysis index at roughly one-third the task cost—alongside **Muse Spark 1.3** and open-weight **Muse Spark Open**.
* **[xAI / SpaceXAI](https://x.ai/api)**: Serves **Grok 4.6** and **Grok 4.7** ($2/$6 standard) with a 2x-speed **Fast / Priority tier** at 2x standard pricing (Grok 4.7 Fast is in Cursor/Grok Build; Priority processing is on the API).
* **[DeepSeek](https://platform.deepseek.com)**: First-party API for **DeepSeek V4.1 Flash** ($0.30/$1.20 peak, half-price off-peak, ~211 tok/s), which hits 845–1,450+ tok/s when called via US/EU ultra-fast hosts above.
* **[Reflection AI](https://reflection.ai/documents/beam-model-tech-report)**: Hosts its Apache 2.0 **Beam 1.0** (501B total / 23B active MoE, 1M context), benchmarked at 357 tok/s ($0.40/$1.20; $0.25/$1.00 on OpenRouter) for coding and agentic tasks.

### Multi-Provider Gateways & Edge Inference

* **[OpenRouter](https://openrouter.ai/)**: Unified API router that lets you dynamically target the fastest or lowest-latency inference host for open-weight models like DeepSeek V4.1 Flash, GLM 5.3, and Beam 1.0.
* **[Vercel AI Gateway](https://vercel.com/changelog/reflection-ai-beam-now-available-on-ai-gateway-for-free)**: Multi-provider gateway offering unified routing across frontier and open models (including free/promotional endpoints like Reflection AI Beam).
* **[Cloudflare Workers AI](https://workers.cloudflare.com/solutions/ai)**: Runs serverless edge inference alongside Cloudflare AI Gateway for low-latency routing and caching across external providers.

---

**Confidence & Caveats:**

* **High confidence:** The provider catalog, Fireworks Ultra-fast GA, OpenAI/Anthropic/xAI Fast & Ultrafast tiers, Inception's December 28 API wind-down, AMD's Taalas acquisition, and Cerebras/Groq/SambaNova/Tenstorrent positioning are directly confirmed by late-2026 documentation and announcements.
* **Less certain / caveats to verify:** Mercury 3's exact intelligence gap relative to open-weight models is difficult to pin down because Inception did not publish a full independent Artificial Analysis Intelligence Index score for Mercury 3; similarly, several ultra-fast endpoints (such as LithosAI, Inco, Systalyze, Makora, and Fireworks Ultra-fast) have narrower model catalogs, preview/early-access pricing, or different rate-limit/concurrency ceilings than hyperscalers. Hardware startups like Etched, Positron, and Tenstorrent primarily distribute via enterprise racks or partner clouds rather than broad self-serve pay-as-you-go token catalogs.
