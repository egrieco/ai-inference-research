# Grok models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Grok 4.6 / 4.7 — xAI

**The reasoning and math specialist.** Grok spends heavily on reasoning, and it shows: 95.6% on SWE-bench (Vals) and a very strong record on mathematical/algorithmic benchmarks. For Rust that is algorithm-heavy — graph traversals, complex data structures, performance-critical systems design — Grok is a legitimately great pick. It's also deeply integrated with X and available on xAI's own cloud and via enterprise OEM deals.

### Criteria
- **Intelligence: ★★★★☆.** Elite reasoning, especially for math-heavy algorithmic work; strong at breaking down hard problems into steps.
- **Code quality: ★★★★☆.** Very good; occasionally over-engineers, but output is consistently correct and well-structured.
- **Speed: ★★★★☆.** Good serving speed on xAI's stack.
- **Efficiency: ★★★★☆.** Solid; ~$0.82 per solved task on Grok 4.6.
- **Cost: ★★★★☆.** **$6/1M** output — reasonable for the quality tier.

### Benchmark highlights
- **Grok 4.6:** Vibe Coding Index **57.1** · SWE-bench (Vals) **95.6%** · LiveBench **48%** · **$6/1M** output · ~$0.82 per solved task.
- **Grok 4.7:** Vibe Coding Index **56.7** · Vibe Code Bench **69.1%** · Terminal-Bench 4 **28.8%** · $6/1M output.
- (Grok's strength is concentrated in reasoning/algorithmic benchmarks rather than terminal-agent benchmarks, so pair it with a strong agent harness.)

### Providers
- **xAI API** (console.x.ai) — first-party; also powers Grok inside X/macOS.
- **OpenRouter** — aggregator access.
- **Cursor** — Grok models are included in Cursor's model pool.
- **AICC** and other multi-model aggregator hubs (e.g., ai.cc's Grok hub).
- **Enterprise on-prem** — xAI models deployed via the Dell xAI factory / xAI private cloud for data-sensitive customers.

### Best for
Algorithm-heavy Rust, competitive programming, math-intensive systems work, and teams that want xAI's reasoning strength at a moderate price.

---
