# OpenAI models — Rust coding details

[← Back to the Rust coding models overview](README.md)

## Company country and inference providers

**Training company:** OpenAI — San Francisco, California, **United States**. (Source: https://www.linkedin.com/company/openai)

| Provider / route | Speed | USD price per 1M input / output | Limits |
|---|---|---|---|
| OpenAI API (first-party, platform.openai.com) | *Reference, model-level:* AA end-to-end 53 tok/s (GPT-6.3 Astra) | GPT-6.3 Astra (Short context): $8 in / $40 out; cached input $0.40; ~1.05M context | Tiered by usage tier — Build: 5,000 RPM / 1M TPM for Astra/Sol/Terra; Launch: 10,000 RPM / 4M TPM; Grow: 15,000 RPM / 40M TPM |

Managed-cloud and aggregator routes (Azure OpenAI / AI Foundry, Amazon Bedrock, OpenRouter) are listed in the Providers sections below; their per-route speed, price, and limits are not published in the sources reviewed.

**Apps (not inference APIs):** Codex CLI / Codex app, GitHub Copilot, Cursor bundle the model. **Self-hosting:** No — GPT weights are proprietary.

**Sources:** https://developers.openai.com/api/docs/models/gpt-6.3-astra ; https://developers.openai.com/api/docs/pricing ; https://platform.openai.com/docs/guides/rate-limits ; https://artificialanalysis.ai/models/gpt-6-3-astra (all accessed Dec 2026).

*Reference speed figures are model-level Artificial Analysis end-to-end or OpenRouter p50 measurements (dynamic; accessed Dec 2026) and do not prove performance on any specific endpoint unless the source identifies that endpoint. "Not published in the sources reviewed" = no figure was found in the specific sources listed here; nothing is estimated.*


## GPT-6.3 Astra — OpenAI

**The best terminal/agentic coder you can buy.** Astra leads the Vibe Coding Index and Terminal-Bench 4 — the benchmarks that most resemble real "make the Rust project build and pass tests" agent loops. If your Rust work is CLI-heavy (which most of it is), this is the model that finishes the job.

### Criteria
- **Intelligence: ★★★★★.** Frontier reasoning; OpenAI's strongest model line. Excellent at long-horizon autonomy and big codebase operations (the GPT-6 family ships a ~1.05M-token context window).
- **Code quality: ★★★★☆.** Very strong, though Rust purists generally rate Anthropic slightly higher on idiom purity. Excellent at writing correct code that passes `cargo test`.
- **Speed: ★★★★☆.** Fast for a frontier model; OpenAI's infrastructure and the Codex-aware serving path give strong token throughput.
- **Efficiency: ★★★★☆.** Strong first-attempt accuracy, especially on agentic/terminal tasks. ~$18.34 per solved LiveBench coding task.
- **Cost: ★★☆.** $40 per 1M output tokens — the priciest on this list. Justified only for hard tasks; use a cheaper model for trivial completion work.

### Benchmark highlights
- Vibe Coding Index: **90.3** — **#1 overall**
- Terminal-Bench 4: **68.7%** — **#1 overall**
- Vibe Code Bench: **85.2%** · LiveBench Coding: **88.6%**
- Output: **$40/1M**; ~$18.34 per solved task (LiveBench)
- Note: the sibling **GPT-6.2 Sol** (~$10/1M) is a cheaper tier with nearly the same code quality; and the **Codex CLI** (gpt-5.x-Codex / GPT-6) is OpenAI's dedicated agentic coding harness — extremely popular for Rust terminal work.

### Providers (all primary access routes)
- **OpenAI API** (platform.openai.com) — first-party; also powers **Codex CLI** and the Codex app.
- **Microsoft Azure OpenAI Service / Azure AI Foundry** — OpenAI's primary enterprise channel; Codex runs on Azure.
- **GitHub Copilot** — Codex-powered; the standard IDE integration.
- **Amazon Bedrock** — AWS now hosts the GPT-6 family (e.g., GPT-6.1 Sol) and GPT-5.x/Codex models with enterprise governance.
- **OpenRouter** — aggregator access.
- *Also available inside:* Cursor (at API list price), and other OpenAI-compatible tools.

### Best for
Terminal/agentic workflows (run tests → read errors → fix loop), large migrations (TypeScript/C++ → Rust), long-running autonomous coding sessions, and "I have a failing crate, go make it green."

---
