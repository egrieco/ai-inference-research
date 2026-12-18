# Favorite Models

## Mistral 5 Flash

[Mistral 5 Flash](https://mistral.ai/news/mistral-5/) is an open-weight mixture-of-experts model built for agentic and coding workloads. It was jointly pretrained with NVIDIA through the Nemotron Coalition and post-trained by Mistral. It is currently in public preview.

- API model ID: `mistral-5-flash`
- Parameters: 422.1B total, 24.1B active
- Context window: 1M tokens
- Maximum output: 256K tokens
- Input: text and images
- Output: text
- Input: $0.21 per 1M tokens ($0.025 per 1M cached input tokens)
- Output: $0.60 per 1M tokens
- License: Mistral Ecosystem Open-Weight License

## Mistral 5 Nano

[Mistral 5 Nano](https://mistral.ai/news/mistral-5/) is the smaller, faster member of the Mistral 5 family, designed for high-volume, latency- and cost-sensitive reasoning and agentic tasks. Like Flash, it is an open-weight mixture-of-experts model developed with NVIDIA and is currently in public preview.

- API model ID: `mistral-5-nano`
- Parameters: 95.2B total, 6.7B active
- Context window: 1M tokens
- Maximum output: 256K tokens
- Input: text and images
- Output: text
- Input: $0.105 per 1M tokens ($0.0125 per 1M cached input tokens)
- Output: $0.30 per 1M tokens
- License: Mistral Ecosystem Open-Weight License

Both models are available through the Mistral API, OpenRouter, and Mistral Vibe paid plans, and their weights can be downloaded from Hugging Face.

## Mercury 3

Built by [Inception Labs](https://www.inceptionlabs.ai/), Mercury 3 is a textual diffusion model that represents the sweet spot between, speed, intelligence, and cost.

- Context window: 1M tokens
- Inference speed: ~1068 tokens per second (according to their own benchmarks)
- Input: $0.10 per 1M tokens
- Output: $0.35 per 1M tokens

It's difficult to compare it directly to other models as I haven't seen open or standard benchmarks. Though from using it extensively, the speed in excellent, behind only Cerebras and Taalas, and the intelligence seems about comparable to Anthropic's Sonnet 5.5.

## Celeris-1 Magnus

[Celeris-1 Magnus](https://celeris.ai/celeris-1-magnus) is another textual diffusion model. It's not quite as smart as Mercury 3, but it does support images and is very fast.

- Context window: 131,072 tokens
- Inference speed: ~305 tokens per second (per Celeris's specs; some coverage cites over 500)
- Input: $0.20 per 1M tokens
- Output: $0.70 per 1M tokens

One note about Celeris, they offer $5 free to test the model, but it expires rather quickly.

## Sonnet and Opus

I've found that for the way I use these inference providers, any version past Sonnet 5 works very well for most coding tasks.

### Claude Sonnet 5.5

Built by [Anthropic](https://www.anthropic.com/), Sonnet 5.5 is the best combination of speed and intelligence in their lineup, aimed at well-scoped coding, agent, and enterprise workloads.

- Context window: 1M tokens
- Inference speed: Fast (Anthropic's comparative latency tier; they don't publish a tokens/sec figure — third-party tests estimate on the order of ~40 tokens/sec)
- Input: $2 per 1M tokens
- Output: $10 per 1M tokens

### Claude Opus 5.5

Anthropic's flagship model for long-running agentic coding and knowledge work, such as multihour autonomous coding agents and large-scale refactoring.

- Context window: 1M tokens
- Inference speed: Moderate (Anthropic's comparative latency tier; noticeably slower than Sonnet)
- Input: $4 per 1M tokens
- Output: $20 per 1M tokens

From talking to friends using these tools, Opus is better for bigger tasks, though there isn't much difference between Opus and Fable/Mythos for creating software. They may actually be worse at coding, though Mythos is excellent at cyber security tasks.

Haiku 5.5 and later are usable, but tend to get stuck in loops rereading files unnecessarily. If told something to the effect of "Stop rereading the files and go ahead with the edits." they do tend to be able to do good work.

While the intelligence of the Anthropic models is excellent, the speed and cost are pretty terrible.
