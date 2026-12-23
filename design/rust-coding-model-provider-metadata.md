# Design: Provider & Corporate-Metadata Layer for `rust-coding-models/`

**Status:** Design only — no files under `rust-coding-models/` are modified by this document.
**Scope:** Add per-model (a) training-company country of base and (b) hosted inference API providers, with provider-choice impact on tokens/second, input/output price, and caps/rate limits, across `rust-coding-models/README.md` and all 13 family pages.
**Explicitly out of scope:** correcting stale/contradictory benchmark, pricing, or status claims found during the prior audit (see "Out-of-scope findings" below). This document plans metadata structure and sourcing rules only; it does not authorize broad content rewrites.

---

## 1. Goals and non-goals

### Goals
1. Every model entry (README comparison tables + each family page) carries two new metadata fields:
   - **Company country** — the country where the *training company* is based (legal HQ, with ambiguity notes where relevant).
   - **Hosted inference API providers** — first-party API, managed clouds, aggregators, and (separately) app integrations and self-hosting.
2. Provider choice is explained as it affects **tokens/second**, **input/output price**, and **caps/rate limits**.
3. The update is **maintainable**: a compact overview table in `README.md` plus per-family provider tables/sections, following one shared schema and one set of sourcing rules.

### Non-goals
- No changes to benchmark scores, rankings, or recommendations.
- No pricing re-verification pass beyond what is needed to label sources/dates.
- No git operations; no edits outside the planned metadata sections.

---

## 2. Current state (why this design)

### 2.1 What exists today
- `rust-coding-models/README.md` holds the comparison tables (pricing, speed/intelligence/context, coding benchmarks, output tokens/task, non-preferred reference, superseded models) and a **Sources** section.
- Each of the 13 family pages (`claude.md`, `openai-gpt.md`, `google-gemini.md`, `deepseek.md`, `mistral.md`, `kimi.md`, `qwen.md`, `glm.md`, `grok.md`, `subq-savant.md`, `intellect.md`, `minimax.md`, `motif.md`) has an informal **"Providers"** bullet list mixing first-party APIs, managed clouds, aggregators, app integrations, and self-hosting in a single undifferentiated list.
- No page states the **country of the training company**; no page separates **app integrations** (Cursor, Copilot, Zed, Claude Code, Le Chat, etc.) from **hosted inference APIs**.
- Speed figures are sometimes given per-source (AA vs OpenRouter p50) but provider/rate-limit effects are not explained.

### 2.2 Gaps this design closes
- **No country field anywhere** → add it.
- **Provider lists are unclassified** → reclassify into four explicit categories (§4).
- **No statement of how provider choice changes speed/price/caps** → add a per-family "provider impact" note (§5).
- **No measurement dates / unknown handling convention** → add sourcing rules (§6).

---

## 3. Terminology and category definitions

Use these exact category labels everywhere (README + family pages) so the taxonomy is consistent:

| Category | Definition | Examples in this corpus |
|---|---|---|
| **First-party API** | The training company's own hosted inference API/console. | Anthropic API, OpenAI API, Google AI Studio/Gemini Developer API, DeepSeek API, Mistral La Plateforme, Moonshot/Kimi API, Alibaba Cloud Model Studio (DashScope), Z.ai API, xAI API, SubQ API, Prime Intellect API |
| **Managed cloud** | Enterprise/managed cloud marketplaces that host the model with governance/billing integration. | Amazon Bedrock, Google Cloud Vertex AI, Microsoft Azure AI Foundry / Azure OpenAI, NVIDIA NIM, Snowflake Cortex |
| **Aggregator / third-party inference** | Multi-model or third-party hosted inference APIs (including OpenRouter and inference clouds). | OpenRouter, Fireworks AI, Together AI, Groq, Cerebras, SiliconFlow, Novita, Hyperbolic, KT |
| **App integration** | End-user applications/tools that bundle the model; **not** an inference API for building your own agent. | Cursor, GitHub Copilot, Claude Code, Codex CLI, Zed, Warp, Replit, Le Chat, X/macOS Grok, Gemini Code Assist |
| **Self-hosting** | Open weights run locally or on your own infrastructure; no hosted API. | vLLM/SGLang/Ollama/llama.cpp on Hugging Face weights |

**Rule:** *App integrations must never be listed as inference API providers.* *Self-hosting is listed separately and is never described as an "API provider."*

---

## 4. Documentation structure

### 4.1 `rust-coding-models/README.md` — compact overview table
Add one new section (suggested title: **"Company country and hosted inference providers"**) placed immediately after the "Model details index" table and before "Model Comparison". It contains a single compact table with one row per **active model family** (13 rows), using the schema in §5.1. Superseded models are **not** repeated here; they remain on family pages.

The README table is the **index**; the per-family tables in §4.2 are the **detail**. The README table must not duplicate full provider lists — it links to the family page anchor instead.

### 4.2 Each family page — per-family provider section
Each of the 13 family pages gets a new subsection (suggested title: **"Company country and inference providers"**) placed **above** the existing informal "Providers" bullet list (or replacing it if the new structured table fully covers it — see §8, step 4). Structure per family:

1. **Company line:** training company legal name, HQ city, **country**, plus an ambiguity note where applicable (§7).
2. **Hosted inference API providers table** (schema §5.2): first-party API, managed clouds, aggregators/third-party inference — each row with the provider's effect on speed, price, and caps.
3. **App integrations** (separate short list; explicitly *not* inference APIs).
4. **Self-hosting** (separate short list; license + runtime notes only).
5. **Provider-choice impact note** (schema §5.3): a short paragraph explaining how the choice of provider changes tokens/second, input/output price, and caps/rate limits for that family, with sources and measurement dates.

---

## 5. Table schemas

### 5.1 README overview table schema

| Column | Content | Rules |
|---|---|---|
| Model family | Family name + link to family page | Must match the "Model details index" names |
| Training company | Legal company name | Use the name that trains the model, not the brand |
| Country | ISO country of HQ | See ambiguity rules §7 |
| First-party API | Yes/No + console name | "No" if no first-party API exists |
| Managed clouds | Comma list or "—" | Only true managed clouds (§3) |
| Aggregators / 3rd-party inference | Comma list or "—" | Includes OpenRouter, Fireworks, Together, etc. |
| App integrations | Comma list or "—" | Never counted as API providers |
| Self-hosting | Yes/No + license | "No" if proprietary weights |
| Details | Link to family page anchor | Anchor to the new provider section |

### 5.2 Per-family hosted inference providers table schema

| Provider | Category | Access route | Tokens/sec effect | Price effect (input/output) | Caps / rate limits | Source + date |
|---|---|---|---|---|---|
| e.g. OpenRouter | Aggregator / 3rd-party | `openrouter.ai/<vendor>/<model>` | p50 tokens/s measured on OpenRouter (distinct from AA) | OpenRouter retail price (may differ from first-party) | OpenRouter rate limits / credit tiers | URL + access date |
| e.g. First-party API | First-party | console URL | Vendor-published or "Not published" | Vendor list price; note peak/off-peak | Vendor concurrency/rate limits | URL + date |

Rules:
- **One row per provider**, not per category, so speed/price/caps are comparable.
- If a provider does not publish a metric, write **"Not published"** — never invent a value.
- Price effect column states the *direction* (e.g., "typically higher than first-party list price") only when a source supports it; otherwise write **"Unknown"**.

### 5.3 Provider-choice impact note schema (per family)

A short structured block:

- **Speed:** which providers publish tokens/s and the measured values (AA end-to-end vs OpenRouter p50 are **different measurements** — label each).
- **Price:** which providers charge list vs retail/aggregator pricing; note peak/off-peak and promotional pricing where relevant.
- **Caps / rate limits:** concurrency limits, RPS/token-per-minute caps, credit-tier-based limit scaling, free-tier restrictions.
- **Unknowns:** explicit list of metrics not published for this family.

---

## 6. Sourcing rules (apply to every new field)

1. **Source hierarchy:** (1) vendor/first-party docs and pricing pages; (2) Artificial Analysis model pages; (3) OpenRouter model pages; (4) other aggregators (Fireworks, Together, etc.) only if directly cited. Corporate/HQ facts: official company site, legal/registry pages, or encyclopedia entries.
2. **Measurement date required:** every speed, price, or cap value added must carry an access/measurement date (e.g., "measured Dec 2026"). The README already states "late December 2026"; new fields inherit that and must name the specific source page.
3. **Dynamic sources are labeled:** OpenRouter p50 speed and Artificial Analysis figures are **dynamic** (change as providers report). Mark them "dynamic — re-check before relying" and do not present them as stable constants.
4. **Peak/off-peak and promotional pricing:** DeepSeek V4.1 Flash 1214 off-peak vs peak and SubQ Savant 1.5's temporary 50% launch discount must each be labeled as such, with the standard (non-discount, non-off-peak) price shown alongside. Promotional rows are never merged into standard price columns.
5. **Unknown / not published convention:** use exactly **"Not published"** (metric exists but vendor does not publish it) and **"Unavailable"** (no independent figure located), matching the README's existing convention. Never fill gaps with estimates.
6. **No unsupported values as facts:** any value that cannot be tied to a source in rule 1 is written as "Unknown" with the attempted source named, and flagged for later verification — not stated as fact.
7. **One canonical location per fact:** country appears in the README overview table and the family page company line (same value); provider details live only on the family page; the README links rather than duplicates.

---

## 7. Ambiguous-headquarters handling

For companies whose corporate base is not a single clean country, record the **legal HQ country** in the Country column and put the nuance in a note — do not pick one silently.

| Company | Country to record | Required note |
|---|---|---|
| MiniMax | Cayman Islands (legal HQ) | Note operating/principal base in Shanghai, China |
| Motif | South Korea | Note if any US/other operational presence is sourced |
| Prime Intellect | United States (incorporated, San Francisco) | Note German-founded (Vincent Weißer, Johannes Hagemann) and globally distributed GPU training |
| SubQ / Subquadratic | United States (San Francisco) | Note distributed workforce across US, UK, UAE |
| xAI / SpaceXAI | United States (Nevada entity; principal place of business Austin, Texas) | Note the SpaceX acquisition / SpaceXAI rebrand and that "xAI" naming in docs is historical |

Rule: the note is mandatory; the Country cell stays a single ISO country so the overview table remains sortable/filterable.

---

## 8. Phased implementation steps (file-by-file)

All steps edit **only** files under `rust-coding-models/` (plus this design file). No git operations.

1. **`rust-coding-models/README.md`** — add the "Company country and hosted inference providers" overview section (§4.1) with the §5.1 table, 13 family rows, links to new family-page anchors. Add one line to **Sources** pointing to the corporate/HQ sources used (§6 rule 1).
2. **`rust-coding-models/claude.md`** — add company line (Anthropic, PBC — San Francisco, United States) + provider section: first-party Anthropic API; managed clouds Bedrock/Vertex AI/Azure AI Foundry; aggregator OpenRouter; app integrations (Claude Code, Cursor, Copilot, Zed, Warp, Replit, etc.) listed separately; self-hosting: No (proprietary). Provider-impact note: first-party vs Bedrock/Vertex/Azure enterprise billing; OpenRouter retail pricing; caps per first-party console.
3. **`rust-coding-models/openai-gpt.md`** — company line (OpenAI — San Francisco, United States); providers: first-party OpenAI API; managed clouds Azure OpenAI/Azure AI Foundry, Amazon Bedrock; aggregator OpenRouter; app integrations (Codex CLI, GitHub Copilot, Cursor) separate; self-hosting: No. Impact note: Azure/Bedrock enterprise governance vs first-party list price; OpenRouter retail price.
4. **`rust-coding-models/google-gemini.md`** — company line (Google/Alphabet — Mountain View, United States); providers: first-party Google AI Studio/Gemini Developer API (note free tier for Helium); managed cloud Vertex AI; aggregator OpenRouter; app integrations (Cursor, Copilot, Gemini Code Assist) separate; self-hosting: No. Impact note: free tier vs paid tier caps.
5. **`rust-coding-models/deepseek.md`** — company line (Hangzhou DeepSeek AI — Hangzhou, Zhejiang, **China**); providers: first-party DeepSeek API (peak/off-peak pricing, concurrency limit); aggregators Fireworks, Together, OpenRouter, SiliconFlow, Novita, Hyperbolic; managed cloud NVIDIA NIM; self-hosting: Yes (MIT, vLLM/SGLang/Ollama/llama.cpp). Impact note: **off-peak vs peak price doubles**; OpenRouter p50 speed differs from AA; concurrency caps.
6. **`rust-coding-models/mistral.md`** — company line (Mistral AI SAS — Paris, **France**); providers per model (Flash/Nano/Large 4): first-party La Plateforme; managed clouds Azure AI Foundry, Bedrock, Vertex AI, Snowflake Cortex; aggregators OpenRouter, Together, Fireworks; self-hosting: Yes (open-weight licenses per model). Impact note: EU data residency via first-party/Azure; preview vs GA pricing.
7. **`rust-coding-models/kimi.md`** — company line (Beijing Moonshot AI — Haidian, Beijing, **China**); providers: first-party Moonshot/Kimi API; aggregators Fireworks (~2× faster on K2.x per vendor), Together, OpenRouter, SiliconFlow; managed cloud NVIDIA NIM; self-hosting: Yes (license per version). Impact note: Fireworks speed advantage vs direct API; K3.2 Flash announced pricing with limited public availability.
8. **`rust-coding-models/qwen.md`** — company line (Alibaba Group / DAMO Academy — Hangzhou, Zhejiang, **China**); providers: first-party Alibaba Cloud Model Studio/DashScope; aggregators Together, Fireworks, OpenRouter, Groq, Cerebras, SiliconFlow, Novita; self-hosting: Yes (Apache 2.0, Qwen3.8-27B on 24 GB GPU). Impact note: Groq/Cerebras ultra-fast serving vs standard hosted; local self-hosting has $0 marginal cost.
9. **`rust-coding-models/glm.md`** — company line (Z.AI Co., Ltd. / Zhipu — Haidian, Beijing, **China**; HKEX-listed). Providers: first-party Z.ai API; aggregators Fireworks, Together, OpenRouter, SiliconFlow; self-hosting: **flag as version-dependent** (AA currently classifies GLM 5.4 as proprietary; earlier GLM variants open-weight) — do not assert open weights for 5.4. Impact note: first-party vs OpenRouter speed (102 AA vs 54 OpenRouter tok/s).
10. **`rust-coding-models/grok.md`** — company line with ambiguity note (§7 xAI/SpaceXAI row: US, Austin TX principal place of business; SpaceX acquisition/rebrand). Providers: first-party xAI API; aggregator OpenRouter; app integrations (Cursor, X/macOS) separate; enterprise on-prem (Dell xAI factory) listed under managed/enterprise, not self-hosting. Impact note: 500K context and long-context 2× billing; rate limits 150 RPS / 50M tokens per minute.
11. **`rust-coding-models/subq-savant.md`** — company line with ambiguity note (§7 SubQ row: US HQ, distributed US/UK/UAE). Providers: first-party SubQ API; aggregator OpenRouter; note additional hosted routes (OpenCode, Vercel, Baseten, Command Code, TrueFoundry, Hopscotch) only if sourced. Impact note: **tiered rate limits** (credit purchases double limits); temporary 50% launch discount vs standard price.
12. **`rust-coding-models/intellect.md`** — company line with ambiguity note (§7 Prime Intellect row: US-incorporated, German founders, distributed GPUs). Providers: first-party Prime Intellect API; aggregator OpenRouter (only sourced route). Impact note: speed figure is OpenRouter-only (163 tok/s); AA index/cost-per-task **Unavailable**.
13. **`rust-coding-models/minimax.md`** — company line with ambiguity note (§7 MiniMax row: Cayman legal HQ, Shanghai operations). Providers: first-party MiniMax platform API; aggregator OpenRouter. Impact note: AA 90 tok/s vs OpenRouter 79–121 tok/s range.
14. **`rust-coding-models/motif.md`** — company line (§7 Motif row: South Korea). Providers: **no first-party API** — pricing/access via OpenRouter/KT only (state this explicitly); aggregator OpenRouter/KT. Impact note: 65 OpenRouter tok/s; no AA index; no first-party price.

---

## 9. Verification checklist

Run after implementation; each item must pass before considering the update complete.

- [ ] Every active model family has a Country value in the README overview table and on its family page, and the two values match.
- [ ] Every family page separates the four categories: first-party API / managed cloud / aggregator-3rd-party inference / app integrations / self-hosting — with app integrations and self-hosting never labeled as API providers.
- [ ] Every provider row in a family table has a source URL and a date, or is marked "Not published"/"Unavailable"/"Unknown".
- [ ] No tokens/sec, price, or cap value appears without a source and measurement date.
- [ ] DeepSeek off-peak vs peak and SubQ launch discount are shown as separate labeled rows, with standard prices alongside.
- [ ] OpenRouter and Artificial Analysis speed figures are labeled as dynamic and as different measurement types (p50 vs end-to-end).
- [ ] All five ambiguous-headquarters companies (MiniMax, Motif, Prime Intellect, SubQ, xAI/SpaceXAI) carry the §7 note.
- [ ] README overview table links resolve to the new family-page anchors.
- [ ] No benchmark score, ranking, or recommendation text was changed.
- [ ] No file outside `rust-coding-models/` was modified; no git operations performed.

---

## 10. Out-of-scope findings (do not fix in this pass)

These were observed during the prior audit and are **recorded here only so they are not silently "fixed"** under the metadata scope. They require separate, explicitly approved corrections:

- **DeepSeek V4 Pro status contradiction:** README/family page say `deepseek-v4-pro` routes to V4.1 Flash since Sept 14, 2026, but the live changelog indicates V4 Pro API service continues with billing unchanged — needs reconciliation.
- **Qwen4 Max output price inconsistency:** `qwen.md` says ~$4.28/1M output while the README comparison table says $4.50/1M.
- **GLM 5.4 openness claim:** repo states AA classifies GLM 5.4 as proprietary; earlier GLM variants were open-weight — the self-hosting line must be version-flagged, not broadly corrected here.
- **Company naming gap:** `grok.md` refers to "xAI" throughout without noting the SpaceX acquisition / SpaceXAI rebrand (addressed only as a metadata note in this design, not a doc rewrite).
- **Mercury 3 (Inception Labs)** wind-down (available only through Dec 28, 2026) is time-sensitive; no metadata row is added for it beyond a pointer to the existing wind-down note.
- Any future-dated model/price claims that could not be confirmed against live sources remain flagged as unverifiable rather than asserted.

---

## 11. Acceptance criteria mapping

| Requirement | Where satisfied |
|---|---|
| Actionable file-by-file plan | §8 (14 steps, one per file) |
| Table schemas | §5.1, §5.2, §5.3 |
| Sourcing rules | §6 |
| Explicit unknowns | §6 rule 5; per-family "Unknowns" in §5.3; §10 |
| Hosted APIs separated from app integrations, managed clouds, self-hosting | §3 category definitions; §4.2 structure |
| Provider choice → tok/s, price, caps | §5.2 columns + §5.3 note |
| Ambiguous HQ handling | §7 |
| No unsupported values as facts | §6 rules 5–6; verification checklist §9 |
