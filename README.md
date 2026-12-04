<a href="https://specstream.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/specstream/.github/main/profile/assets/readme-banner-night.png">
    <img src="https://raw.githubusercontent.com/specstream/.github/main/profile/assets/readme-banner-day.png" alt="SpecStream" width="100%">
  </picture>
</a>

# SpecStream

**The live web data engine.**

[![SpecStream DA](https://api.specstream.ai/v1/badge/authority?domain=stripe.com)](https://specstream.ai/tools/backlink-checker)

Search, extract and monitor the live web through one API and one MCP server. Every value comes back with its source URL and the time it was read.

- **#1 on WideSearch and 99 on SimpleQA Verified.** Every raw answer and score file is public: [scores and method](https://specstream.ai/benchmarks).
- **Our own index of 6.7 billion web pages, hosted in Frankfurt, Germany, in the EU.** Each search runs on the index and on the live web at once.
- **$2 of credit when you sign up, no card.** [Create an account](https://specstream.ai/signup).

The badge above is live: it reads stripe.com's authority from our link graph each time this page loads. Put one for your own domain on any page, free and with no key.

## Start here

| | |
| --- | --- |
| **Search and Extract API** | Fast search at $1 per 1,000 calls and Markdown extract at $0.80 per 1,000 pages, with $2 of credit at [sign up](https://specstream.ai/signup) and no card. **$49 once buys 80,000 fast searches that never expire:** [specstream.ai/deals](https://specstream.ai/deals) |
| **Google Custom Search ends January 1, 2027** | Find and move every call in one command: `pip install google-cse-migrator` then `google-cse-migrator .`, or `npx @specstream/google-cse-migrator .` with nothing to install. Or paste your code at [specstream.ai/tools/google-cse-migrator](https://specstream.ai/tools/google-cse-migrator). The same JSON comes back, so your parsing code stays. |
| **Open Web Authority 100K** | The 100,000 most linked commercial domains, ranked by the link graph of a 223.9 million domain index. CC BY 4.0, DOI [10.5281/zenodo.24798026](https://doi.org/10.5281/zenodo.24798026), repo [open-web-authority](https://github.com/Specstreamai/open-web-authority). Check any domain free at the [backlink checker](https://specstream.ai/tools/backlink-checker), or 50 domains per CI run with [open-backlink-check-action](https://github.com/Specstreamai/open-backlink-check-action). |
| **EU DORA fourth party scanner** | The subprocessors behind each of your ICT providers, with GLEIF LEIs and Register of Information rows, free at [specstream.ai/tools/dora-subprocessor-check](https://specstream.ai/tools/dora-subprocessor-check) and in CI with [dora-subprocessor-check-action](https://github.com/Specstreamai/dora-subprocessor-check-action). The weekly DORA Monitor covers up to 100 providers for $199 a month: [specstream.ai/subprocessor-monitor](https://specstream.ai/subprocessor-monitor) |
| **Hosted MCP and x402** | One remote MCP server at `https://api.specstream.ai/mcp` for Claude, Cursor, Windsurf and every MCP client. Agents with no account pay per call in USDC with [x402](https://specstream.ai/x402). |

## Open Source Claude Code Skills (Free, MIT, No API Key Required)

Four audits your agent runs end to end, each with its playbooks, a standard library Python script and tests. Add any one marketplace and all four install from it.

| Skill | What it does | Install in Claude Code |
| --- | --- | --- |
| [open-govcon-recompete-audit](https://github.com/Specstreamai/open-govcon-recompete-audit) | Ranks the US federal prime contracts ending 2026 to 2028 by NAICS, agency and incumbent, zero option year contracts first, into a BD ready report and CSV | `/plugin marketplace add Specstreamai/open-govcon-recompete-audit`<br>`/plugin install open-govcon-recompete-audit@specstream` |
| [open-dora-audit](https://github.com/Specstreamai/open-dora-audit) | EU DORA fourth party audit: your ICT vendors' subprocessors, GLEIF LEI health, concentration score and ESA `B_05.01` and `B_05.02` CSVs | `/plugin marketplace add Specstreamai/open-dora-audit`<br>`/plugin install open-dora-audit@specstream` |
| [open-backlink-audit](https://github.com/Specstreamai/open-backlink-audit) | Domain authority, referring domain gap and anchor text audit against your competitors, with a live authority badge | `/plugin marketplace add Specstreamai/open-backlink-audit`<br>`/plugin install open-backlink-audit@specstream` |
| [open-cse-migration](https://github.com/Specstreamai/open-cse-migration-skill) | Finds every Google Custom Search JSON API call in a repo, prices the move and patches it before the January 1, 2027 shutdown | `/plugin marketplace add Specstreamai/open-cse-migration-skill`<br>`/plugin install open-cse-migration@specstream` |

Live versions of the same work: [expiring contract lookup](https://specstream.ai/tools/expiring-contract-lookup) · [domain intel](https://specstream.ai/tools/domain-intel) · [DORA API](https://specstream.ai/dora-api) · [Backlinks API](https://specstream.ai/backlinks-api)

## APIs

| API | Calls | Price |
| --- | --- | --- |
| [Web Search API](https://specstream.ai/search-api) | `GET /v1/web-search`. Drop in for Google Custom Search (`/customsearch/v1`), Tavily, Exa, Firecrawl, SerpApi, Brave and Serper: change the base URL, keep your code. | $1 per 1,000 on the fast tier, $5 per 1,000 on the default tier |
| [Extract API](https://specstream.ai/extract-api) | `POST /v1/extract`. Read 20 of 20 real pages with 97% fewer tokens than raw HTML on the [open benchmark](https://github.com/Specstreamai/url-to-markdown-benchmark). | $0.80 per 1,000 pages |
| [Link Graph API](https://specstream.ai/backlinks-api) | `GET /v1/authority`, `/v1/backlinks`, `/v1/anchors`, `/v1/site-intel`. Authority, rank, referring domains, anchor texts and site profiles for 223.9 million scored domains, from our own index with no live crawl. | `/v1/authority` $0.50 per 1,000 (1 to 10 domains a call), `/v1/backlinks` $4, `/v1/anchors` $3, `/v1/site-intel` $10 per 1,000 |
| [DORA Subprocessor API](https://specstream.ai/dora-api) | `GET /v1/data/dora/subprocessors`. A vendor's subprocessors as DORA Register of Information `B_05.01` and `B_05.02` rows, each with its GLEIF LEI and ultimate parent LEI, as JSON or ESA ready CSV. | $0.05 a lookup with a key, or $0.05 in USDC per call over x402 with no account |
| [Deep Search](https://specstream.ai/deep-search) | Ask in plain words, get every match on the live web in structured rows, once or on a schedule. | 5¢, 15¢ or $1 a row |

## MCP server

Listed on the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.specstream) as `ai.specstream/specstream` 1.4.0. Hosted at `https://api.specstream.ai/mcp` (Streamable HTTP, Bearer key or OAuth).

| Preset | Hosted URL | Local (stdio) |
| --- | --- | --- |
| Search and page reading | `https://api.specstream.ai/mcp?tools=search` | `SPECSTREAM_MCP_TOOLS=search uvx specstream-mcp-stdio` |
| Link graph | `https://api.specstream.ai/mcp?tools=links` | `SPECSTREAM_MCP_TOOLS=links uvx specstream-mcp-stdio` |
| DORA subprocessors | `https://api.specstream.ai/mcp?tools=dora` | `SPECSTREAM_MCP_TOOLS=dora uvx specstream-mcp-stdio` |
| Every tool | `https://api.specstream.ai/mcp` | `uvx specstream-mcp-stdio` |

The local proxy is [`specstream-mcp-stdio`](https://pypi.org/project/specstream-mcp-stdio/) 1.2.10 on PyPI, for clients such as Claude Desktop that start local servers only. Ready configs for eight clients: [`mcp-web-data-starter`](https://github.com/Specstreamai/mcp-web-data-starter). Setup for every client: [specstream.ai/docs/mcp](https://specstream.ai/docs/mcp).

## Free tools, no signup

| Tool | What it does |
| --- | --- |
| [URL to Markdown](https://specstream.ai/tools/url-to-markdown) | Any page as clean Markdown, ready for an LLM |
| [Backlink checker](https://specstream.ai/tools/backlink-checker) | Authority, rank, referring domains and anchors for any domain, plus your own live badge |
| [DORA subprocessor check](https://specstream.ai/tools/dora-subprocessor-check) | A SaaS vendor's subprocessors with their LEIs, as Register of Information rows |
| [Google CSE migrator](https://specstream.ai/tools/google-cse-migrator) | Move a Custom Search JSON API call before Google closes it on January 1, 2027 |
| [Domain intel](https://specstream.ai/tools/domain-intel) | Authority, rank, site profile, contacts and top anchors of a domain in one view |
| [Token tax calculator](https://specstream.ai/tools/token-tax-calculator) | How many tokens a search reply puts in front of your model, and what that costs per 1,000 searches |
| [Domain profiles](https://specstream.ai/data/domain/stripe.com) | A public page per domain with its authority, referring domains, rank and top backlinks, for example stripe.com |

## Open developer kits (MIT)

| Repo | What is in it |
| --- | --- |
| [mcp-web-data-starter](https://github.com/Specstreamai/mcp-web-data-starter) | One command MCP install for Claude Code, Claude Desktop, Cursor, Windsurf, Cline, Codex, OpenCode and VS Code, with `search`, `links` and `dora` presets |
| [url-to-markdown-benchmark](https://github.com/Specstreamai/url-to-markdown-benchmark) | Benchmark URL to Markdown extractors on 20 real pages: pages read, latency, clean tokens, boilerplate and cost per 1,000 pages |
| [open-backlink-checker](https://github.com/Specstreamai/open-backlink-checker) | Bulk domain authority, backlinks, anchor texts and live badges from your terminal, in Python and Node.js |
| [dora-roi-generator](https://github.com/Specstreamai/dora-roi-generator) | DORA Register of Information `B_05.01` and `B_05.02` from a list of SaaS vendors, with GLEIF LEIs and fourth party concentration |
| [google-cse-shutdown-migrator](https://github.com/Specstreamai/google-cse-shutdown-migrator) | Find every Google Custom Search JSON API call in a codebase and move it to an endpoint with the same JSON |
| [specstream-for-clay](https://github.com/Specstreamai/specstream-for-clay) | Copy and paste Clay HTTP API columns: search, extract, domain authority, subprocessors with LEIs and cited account briefs |
| [specstream-templates](https://github.com/Specstreamai/specstream-templates) | Ready to import n8n, Open WebUI, Dify and Activepieces templates for live search, extraction and cited research |

## More flagship repos

| Repo | What is in it | Live |
| --- | --- | --- |
| [google-custom-search-replacement](https://github.com/Specstreamai/google-custom-search-replacement) | Drop in `/customsearch/v1` wrappers for Python, LangChain, TypeScript, Go and cURL, with a parity benchmark. $1 per 1,000 searches, against $5 per 1,000 at Google. | [Migration tool](https://specstream.ai/tools/google-cse-migrator) |
| [web-search-api-benchmarks](https://github.com/Specstreamai/web-search-api-benchmarks) | Reproducible cost, latency and token benchmarks for SpecStream, Google CSE, Exa, Tavily, Firecrawl, Brave and SerpApi. The [token tax](https://github.com/Specstreamai/web-search-api-benchmarks/tree/main/token-tax) run of December 3, 2026 (300 calls): Exa with text sends 13.0x and Tavily with raw content 17.1x the tokens of SpecStream compact. | [Token tax calculator](https://specstream.ai/tools/token-tax-calculator) |
| [awesome-web-search-benchmarks](https://github.com/Specstreamai/awesome-web-search-benchmarks) | All 15 public web search, research and extraction benchmarks, with scores, prices and a runner that reproduces a comparison on any search API. | [Scores and method](https://specstream.ai/benchmarks) · [Raw traces](https://huggingface.co/datasets/SpecStreamAI/benchmark-results) |
| [specstream-agent-starters](https://github.com/Specstreamai/specstream-agent-starters) | Starters for Claude, Cursor, Windsurf, OpenAI Agents SDK, LangChain, CrewAI and Vercel AI SDK, plus an agent that pays per call in USDC on Base with x402. | [MCP setup](https://specstream.ai/docs/mcp) |
| [saas-ai-subprocessors-2026](https://github.com/Specstreamai/saas-ai-subprocessors-2026) | The GDPR subprocessor lists of 6,812 SaaS and AI companies. 1,946 name Anthropic and 1,836 name OpenAI. | [Subprocessor checker](https://specstream.ai/tools/subprocessor-checker) · [Dataset](https://huggingface.co/datasets/SpecStreamAI/saas-ai-subprocessors-2026) |
| [wiki-binary-int8-bench](https://github.com/Specstreamai/wiki-binary-int8-bench) | 47 million Wikipedia vectors searched in 6 GB of RAM: binary Hamming on AVX-512 VPOPCNTDQ, then an int8 rescore from NVMe. Standalone C and Python. | [Paper](https://specstream.ai/blog/millisecond-semantic-retrieval-47m-wikipedia-6gb-ram) |

## Open datasets (CC BY 4.0)

Released December 2026. Every row carries its source URL.

| Dataset | In it | Get it |
| --- | --- | --- |
| Open Web Authority 100K | The 100,000 most linked commercial domains, ranked by the link graph of a 223.9 million domain index. DOI 10.5281/zenodo.24798026 | [GitHub](https://github.com/Specstreamai/open-web-authority) · [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/open-web-authority) · [Zenodo](https://doi.org/10.5281/zenodo.24798026) |
| EU DORA SaaS subprocessors with LEI | 10,000 vendor and subprocessor pairs across 4,724 software companies, each with its GLEIF LEI and parent LEI | [GitHub](https://github.com/Specstreamai/eu-dora-saas-subprocessors-lei) · [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/eu-dora-saas-subprocessors-lei) · [Kaggle](https://www.kaggle.com/datasets/specstream/eu-dora-saas-subprocessors-lei) |
| US federal contracts expiring 2026 to 2028 | The 10,000 highest value contracts, $2.16 trillion of potential value, with incumbent, agency and NAICS | [GitHub](https://github.com/Specstreamai/us-federal-expiring-contracts-2026-2028) · [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-federal-expiring-contracts-2026-2028) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-federal-expiring-contracts-2026-2028) |
| US H1B visa sponsors 2026 | The top 10,000 sponsors, 1.73 million certified H1B cases, with roles, median wages and DOL sources | [GitHub](https://github.com/Specstreamai/us-h1b-visa-sponsors-2026) · [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-h1b-visa-sponsors-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-h1b-visa-sponsors-2026) |
| FDA warning letters and 510(k) | 6,639 FDA records since January 2025: 1,089 warning letters and 5,550 510(k) decisions, each linked on fda.gov | [GitHub](https://github.com/Specstreamai/fda-warning-letters-510k-2025-2026) · [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/fda-warning-letters-510k-2025-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/fda-warning-letters-510k-2025-2026) |
| US commercial building permits 2026 | 2,500 permits of $250K and up sampled from 49,455, with city portal sources; street addresses and contractors left out | [GitHub](https://github.com/Specstreamai/us-commercial-building-permits-2026) · [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-commercial-building-permits-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-commercial-building-permits-2026) |

| EU DORA ICT vendor concentration | 1,586 vendors ranked by how many of 6,692 software companies name them, with LEI and parent LEI | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/eu-dora-ict-vendor-concentration-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/eu-dora-ict-vendor-concentration-2026) |
| SEC private fund administrators and prime brokers | 3,994 administrators, prime brokers, custodians and auditors, counted over 126,391 private funds | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-private-fund-administrators-prime-brokers-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-private-fund-administrators-prime-brokers-2026) |
| EU and UK construction tenders | 2,000 open construction and engineering tenders from 38 countries, of 7,654 open | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/eu-uk-construction-public-tenders-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/eu-uk-construction-public-tenders-2026) |
| US retail and franchise store locations | 10,000 store rows and the footprint of 447 brands across 243,844 US locations | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-retail-franchise-store-locations-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-retail-franchise-store-locations-2026) |
| Top websites by product listings | 10,000 domains ranked by product pages, with authority, platform and country | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/top-websites-by-product-listings-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/top-websites-by-product-listings-2026) |
| Web search API token tax | 300 live calls across SpecStream, Exa and Tavily: tokens, latency and whether the answer is in the reply | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/web-search-api-token-tax-benchmark-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/web-search-api-token-tax-benchmark-2026) · [Calculator](https://specstream.ai/tools/token-tax-calculator) |

## Live datasets

Each page is a dataset we keep current, with a source URL on every row. The same request runs on a schedule as a monitor, hourly to yearly.

| Dataset | Rows | Open sample |
| --- | --- | --- |
| [Companies using a technology](https://specstream.ai/data/companies-using) | 374,916 companies across 265 technologies | |
| [Companies adopting AI infrastructure](https://specstream.ai/data/ai-adoption) | 3,232 companies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/saas-ai-subprocessors-2026) |
| [Commercial building permits, $250K and up](https://specstream.ai/data/commercial-permits) | 77,107 permits | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-commercial-building-permits-2026) |
| [Funded startups on SEC Form D](https://specstream.ai/data/funded-startups) | 12,444 startups | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-sec-form-d-startup-funding-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-startup-funding-rounds) |
| [Enterprise ecommerce stores](https://specstream.ai/data/enterprise-stores) | 166,928 stores | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/enterprise-ecommerce-stores-tech-2026) |
| [H1B sponsors and PERM employers](https://specstream.ai/data/h1b-sponsors) | 182,280 employers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-h1b-perm-visa-sponsors-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-h1b-perm-employers-sample) |
| [OSHA violations and penalties](https://specstream.ai/data/osha-violations) | 177,584 inspections | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-osha-safety-inspections-penalties-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/osha-workplace-citations-sample) |
| [SEC investment advisers by AUM](https://specstream.ai/data/ria-by-aum) | 18,156 advisers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/sec-investment-advisers) · [Kaggle](https://www.kaggle.com/datasets/specstream/sec-investment-advisers-sample) |
| [Ecommerce brands by platform](https://specstream.ai/data/ecommerce-brands) | 898,095 brands | |

Row counts read on December 1, 2026. All datasets: [specstream.ai/data](https://specstream.ai/data) · [Hugging Face](https://huggingface.co/SpecStreamAI) · [Kaggle](https://www.kaggle.com/specstream)

## SDKs and plugins

| Install | For |
| --- | --- |
| `npm i @specstream/sdk` | TypeScript and Node (1.4.0) |
| `pip install specstream-client` | Python, plus the `specstream` command (1.6.0) |
| `uvx specstream-mcp-stdio` | Local MCP server for Claude Desktop and other stdio clients (1.2.10) |
| `npm i @specstream/ai-sdk` | Vercel AI SDK tools |
| `pip install langchain-specstream` | LangChain tools and a retriever |
| `pip install llama-index-tools-specstream` | LlamaIndex |
| `pip install crewai-specstream` | CrewAI |
| `pip install pydantic-ai-specstream` | Pydantic AI |
| `pip install gpt-researcher-specstream` | GPT Researcher |
| `pip install specstream-haystack` | Haystack |
| `pip install prefect-specstream` | Prefect |

Plugins for Claude Code, Cursor, VS Code and more, the n8n node and a GitHub Action are in [`specstream/specstream-tools`](https://github.com/specstream/specstream-tools). The organization is at [github.com/specstream](https://github.com/specstream).

[Website](https://specstream.ai) · [Docs](https://specstream.ai/docs) · [Pricing](https://specstream.ai/pricing) · [Benchmarks](https://specstream.ai/benchmarks) · [support@specstream.ai](mailto:support@specstream.ai)

## Related data and plans

* Side by side: [SerpApi alternative](https://specstream.ai/alternatives/serpapi), [Exa alternative](https://specstream.ai/alternatives/exa), [Tavily alternative](https://specstream.ai/alternatives/tavily), [Firecrawl alternative](https://specstream.ai/alternatives/firecrawl)
* Open samples with DOIs: [SpecStream tools](https://zenodo.org/records/23904369) and [Open Web Authority 100K](https://zenodo.org/records/24798026)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
