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

From talking to friends using these tools, Opus is better for bigger tasks, though there isn't much difference between Opus and Fable/Mythos for creating software. They may actually be worse at coding, though Mythos is excellent at cyber security tasks.

Haiku 5.5 and later are usable, but tend to get stuck in loops rereading files unnecessarily. If told something to the effect of "Stop rereading the files and go ahead with the edits." they do tend to be able to do good work.

While the intelligence of the Anthropic models is excellent, the speed and cost are pretty terrible.
