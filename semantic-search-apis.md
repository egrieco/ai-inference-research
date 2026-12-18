# Semantic Search APIs

[Artificial Analysis Search Index](https://artificialanalysis.ai/agents/search-api#cost)

*Prices and free-tier terms below were checked against the providers' public pages in December 2026. They can change; follow the pricing links before making a purchasing decision.*

## Evaluation Criteria

- Search result quality
- Cost for basic search
- Free requests or credits per month
- Does registration require a credit card?
- Other tools beyond basic search?
- Any other interesting criteria for comparison

For a consistent quality comparison, the scores below use the [Artificial Analysis Search Index](https://artificialanalysis.ai/agents/search-api), with data dated December 10, 2026. It measures search-enabled answer quality using the same answer model and agent harness for each provider. Scores are for the named configuration, not every plan or search mode.

"Basic search" below means an ordinary, lower-cost web-search request with up to 10 results unless noted otherwise. Prices are in USD per 1,000 requests; additional results, full-page content, and other endpoints may cost extra.

## Best Providers

Roughly in order of best to not quite as good based on a balance of price, quality, and generosity of free tier.

### 1. [Octen](https://octen.ai/)

Outstanding balance of low price, high quality, wide range of tools. Searches can also be run directly on the site.

- **Search result quality:** Best overall score on the Artificial Analysis index: **86** for Octen Search (premier, dynamic), with 94% on BrowseComp. The cheaper Fast configuration scores **82**, with 92% on BrowseComp, and had the fastest measured time per individual query at **0.17 seconds**. These are different configurations with different prices, so compare the mode you intend to use rather than treating the scores as interchangeable.
- **Cost for basic search:** Web Search (Fast) is **$1 per 1,000 calls**. The first 10 full-content results per search are included; additional full-content results cost $0.50 per 1,000. Web Search Premier is **$3.75 per 1,000 calls**. Pulse Search, intended for queries likely to point to a known documentation or official page, starts at **$0.10 per 1,000 calls**, but is not a like-for-like general web search. An optional Standard plan costs **$20/month** for unlimited Web Search, although requests may queue at busy times and full content is billed separately on the plan.
- **Free requests or credits per month:** **$5 in free balance at registration**, equivalent to about 5,000 Web Search calls at the pay-as-you-go rate. This appears to be a one-time signup allowance rather than a recurring monthly credit grant. New accounts also start on a free tier with up to **10 QPS**; adding credits raises this to 20 QPS. This is a rate limit, not a free monthly request allowance.
- **Does registration require a credit card?** **No** for the free signup balance; a card or other payment method is needed to add credits or subscribe.
- **Other tools beyond basic search?** Yes, an unusually broad set: Broad Search, Pulse Search, image and video search, news/business/place/design search, page extraction, topic and page monitoring, text and multimodal embeddings, grounded answers, search agents, and deep research. MCP, CLI, SDKs, agent skills, and numerous agent-framework integrations are available.
- **Other interesting criteria:** Domain, date, and language filters; minute-level index updates; real-time usage and spending monitoring; no use of queries or data for model training; and optional guaranteed-throughput QPS plans with SLAs. The low Pulse price is attractive for known-page lookups, while Broad Search can generate multiple underlying searches and therefore needs separate cost consideration.
- **Sources:** [Pricing](https://docs.octen.ai/overview/pricing), [FAQs](https://docs.octen.ai/resources/faqs), [Artificial Analysis benchmark](https://artificialanalysis.ai/agents/search-api).

### 2. [Keenable](https://keenable.ai/)

Good quality and by far the most generous recurring free allowance among these providers.

- **Search result quality:** **83** for Keenable Search (pro) and **82** for realtime on the Artificial Analysis index. Both scored 88 F1 on DeepSearchQA; BrowseComp accuracy was 87% and 86%, respectively. Average total task time was 17.2 and 16.6 seconds in the December 10 benchmark data.
- **Cost for basic search:** **$4 per 1,000 requests** on cloud pay as you go. One request can return **up to 50 results** for the same price, unlike providers that include only 10 and charge for more. Dedicated capacity at **100+ requests per second** costs **$1 per 1,000 requests**, with cloud or on-premises deployment. Intermediate volumes can receive a custom quote.
- **Free requests or credits per month:** **100,000 requests per organization per month**, covering search and fetch. The allowance resets monthly on the organization's creation day, and free requests are spent before purchased credits. Eligible startups can receive $5,000 in credits valid for six months; academic programs also offer 100,000 credits monthly.
- **Does registration require a credit card?** **No.** Signup, an API key, and the monthly allowance are available without one; a card is only needed to buy credits or enable auto top-up. The API, MCP server, and CLI also offer a keyless shared public pool of **1,000 requests per hour per IP per endpoint**, subject to a 10 RPS limit.
- **Other tools beyond basic search?** Indexed and live page fetching, Live Monitors, MCP, CLI, SDKs, and integrations. Real-time and pro search modes are metered separately but currently draw one credit per call. High-volume customers can deploy on premises and obtain zero data retention.
- **Other interesting criteria:** Default API-key limit of **10 RPS**, with no hourly cap; higher limits are available. Each result can include title, URL, descriptions/snippets, publication date, and indexing time where known. Every response reports its exact usage cost. Keyless usage and pay-per-call access through x402 reduce the commitment needed for experimentation, although the keyless pool is shared and not intended as a production allowance.
- **Sources:** [Pricing and FAQ](https://keenable.ai/pricing), [Artificial Analysis benchmark](https://artificialanalysis.ai/agents/search-api).

### 3. [Exa](https://exa.ai/)

The established leader, with a broad product ecosystem and strong benchmark results, but generally higher search prices and a much smaller free allowance than Keenable.

- **Search result quality:** **82** on the Artificial Analysis index for both Exa Search (lite, objective) and (auto, objective). Both scored 89 F1 on DeepSearchQA, 85% on BrowseComp, and 73% on AA-Omniscience. Average total task time was 15.0 seconds for Lite and 19.5 seconds for Auto.
- **Cost for basic search:** **Lite Search is $4 per 1,000 requests** and **Auto Search is $7 per 1,000**, each including up to 10 results. Results beyond 10 cost $1 per 1,000 additional results. Deep Search costs $12 per 1,000 requests. Page text, highlights, summaries, and some other content options can add charges, so the headline request price is not necessarily the total cost of a content-rich response.
- **Free requests or credits per month:** **$10 in credits every month**, plus a **$10 one-time onboarding bonus**. Exa describes the monthly grant as approximately **2,500 Lite searches**. Eligible startups can receive substantially larger grants.
- **Does registration require a credit card?** **No** for the Starter free tier; Exa explicitly states that no payment method is required. Payment is needed for paid usage beyond the free credits.
- **Other tools beyond basic search?** Contents extraction, asynchronous Agent/deep research, Monitors, Answers, Websets for company and people lists, Snapshot historical search, Library, Decisions, Exa Connect third-party data, and MCP. Its index and search categories cover code and documentation, companies and people, financial markets, research, legal and public records, and other specialized domains.
- **Other interesting criteria:** Starter includes **10 Search QPS**, up to 100 results per search, and 50 Agent concurrency; Developer raises this to 25 Search QPS. Growth and Enterprise options add zero data retention, contractual terms, and compliance features. With more than 50 integrations and a long-established ecosystem, Exa is often the easiest option to adopt, but compare the full payload cost rather than just the base search rate.
- **Sources:** [Pricing](https://exa.ai/pricing), [pricing reference](https://exa.ai/docs/reference/pricing), [Artificial Analysis benchmark](https://artificialanalysis.ai/agents/search-api).

### 4. [Epochal](https://epochal.com/)

Best known for time-gated search and page extraction, but its Live Search API is also a strong general-purpose option. Particularly interesting for reproducible research, forecasting, and backtesting.

- **Search result quality:** **85** on the Artificial Analysis index, second to Octen Premier in the December 10 data. It scored 90 F1 on DeepSearchQA, 93% on BrowseComp, and 73% on AA-Omniscience, with the lowest average total task time among these providers at **14.6 seconds**. Epochal also publishes time-gated and live-search benchmarks; vendor-run arena results should be assessed separately from the common Artificial Analysis harness.
- **Cost for basic search:** Live Search is **$5 per 1,000 requests**, including up to 10 results; additional results cost $1 per 1,000. Live Fetch is **$1 per 1,000 requests**. Time Portal Search costs **$10 per 1,000 requests**, plus $2 per 1,000 for each result above 10, and Time Portal Fetch costs $2 per 1,000. Pay-as-you-go Time Portal coverage and functionality are limited; full access requires an Enterprise arrangement.
- **Free requests or credits per month:** **$10 in free credit every month**, equivalent to about **2,000 Live Search requests** at the base rate if spent entirely on search. The free tier includes full Live Search coverage but limited Time Portal coverage. A hosted MCP option allows **200 live requests per day without an account**. Students and researchers can apply for additional credits.
- **Does registration require a credit card?** **No** for the free monthly credit; Epochal explicitly states "No card needed." The no-account hosted MCP is also card-free.
- **Other tools beyond basic search?** Live Fetch, Time Portal historical search and fetch, a Time Portal Sandbox for running code against a past-web environment, hosted MCP, CLI, and Python and Rust SDKs. Its distinguishing feature is the ability to search and retrieve the web as it existed on a past date, rather than merely filtering current results by publication date.
- **Other interesting criteria:** Time Portal advertises more than **1 trillion archived pages**, **7 trillion tracked URLs**, and **30+ years of history**; Live Search advertises more than **200 billion indexed pages**. These scale claims are provider-reported. Enterprise options include full Time Portal coverage, higher limits, zero data retention, SLAs, and monthly invoicing.
- **Sources:** [Pricing](https://epochal.com/pricing), [product overview and FAQ](https://epochal.com/), [Artificial Analysis benchmark](https://artificialanalysis.ai/agents/search-api).

### 5. [Parallel](https://parallel.ai/)

Strong quality, very cheap fast search, and an unusually wide agent-oriented toolset. The API signup requires a card, but a free hosted MCP now makes personal experimentation possible without an account.

- **Search result quality:** **83** for Parallel Search (advanced, objective) and **82** for Fast on the Artificial Analysis index. Advanced scored 89 F1 on DeepSearchQA, 87% on BrowseComp, and 74% on AA-Omniscience; Fast scored 89, 84%, and 72%, respectively. Advanced averaged 25.0 seconds per task versus 16.2 seconds for Fast, reflecting the different depth/latency tradeoff.
- **Cost for basic search:** The mode literally named **Basic costs $5 per 1,000 requests**. **Turbo and Fast both cost $1 per 1,000**, while Advanced also costs $5. Every mode includes 10 results and excerpts; additional results cost $1 per 1,000. Thus Parallel's cheapest general search is very inexpensive, but Turbo/Fast and Basic/Advanced are not equivalent in depth or latency.
- **Free requests or credits per month:** The Build plan advertises **up to $80 in signup credits plus $5 per month with a card on file**, also described as up to **5,000 free requests per month** at the $1 Fast/Turbo rate. The actual signup amount can vary. Separately, the Launch hosted MCP offers free web search and page fetching for personal use with **no account**, but with variable limits rather than a guaranteed monthly quota.
- **Does registration require a credit card?** **Yes for a Build API account** and its recurring monthly credit. **No account or card is needed for the limited Launch hosted MCP**, which is suitable for trying the service in supported AI tools.
- **Other tools beyond basic search?** Extract, Decisions, Task API for asynchronous research, Responses, FindAll, Entity Search, Monitor API, Images, Places, Shopping, Flights, Hotels, data connectors, MCP, CLI, and Python/TypeScript SDKs. Monitor starts at **$3 per 1,000 checks** and supports ongoing topic/entity tracking.
- **Other interesting criteria:** Search modes range from roughly **200 ms to 3 seconds**; Build includes 600 Search/Extract requests per minute, while Scale raises this to 3,000 per minute excluding Turbo. Results include token-efficient excerpts, and Parallel describes calibrated confidence, citations, source excerpts, and reasoning traces through its Basis framework. SOC 2 Type II is included on paid plans; zero data retention requires Scale plus a signed agreement or an Enterprise contract.
- **Sources:** [Plan pricing](https://parallel.ai/pricing), [API pricing](https://docs.parallel.ai/getting-started/pricing), [Search modes](https://parallel.ai/products/search), [Artificial Analysis benchmark](https://artificialanalysis.ai/agents/search-api).

## Quick Comparison

| Provider | Basic/lower-cost search per 1,000 | Recurring free allowance | Card for API signup? | AA Search Index score* |
| --- | ---: | --- | --- | ---: |
| Octen | $1 Web Search Fast; $3.75 Premier | No recurring grant found; $5 one-time signup credit | No | 82 Fast; 86 Premier |
| Keenable | $4, with up to 50 results per request | 100,000 requests/month | No | 82 realtime; 83 pro |
| Exa | $4 Lite; $7 Auto | $10/month, about 2,500 Lite searches | No | 82 Lite and Auto |
| Epochal | $5 Live Search | $10/month, about 2,000 Live searches | No | 85 |
| Parallel | $1 Turbo/Fast; $5 Basic/Advanced | $5/month with card; separate free hosted MCP | Yes for Build; no for hosted MCP | 82 Fast; 83 Advanced |

\* Artificial Analysis data dated December 10, 2026. Configurations differ in price and behavior; the scores should not be treated as a single like-for-like price tier. Free-credit search equivalents are approximate and assume the entire allowance is spent on the named base search endpoint.
