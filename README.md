<a href="https://specstream.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/specstream/.github/main/profile/assets/readme-banner-night.png">
    <img src="https://raw.githubusercontent.com/specstream/.github/main/profile/assets/readme-banner-day.png" alt="SpecStream" width="100%">
  </picture>
</a>

# SpecStream

**The live web data engine.**

Search, extract and monitor the live web through one API and one MCP server. Every value comes back with its source URL and the time it was read.

- **#1 across 15 public web search and extraction benchmarks.** Every raw answer and score file is public: [scores and method](https://specstream.ai/benchmarks).
- **Our own index of 6.7 billion web pages, hosted in Frankfurt, Germany, in the EU.** Each search runs on the index and on the live web at once.
- **$2 of credit on sign-up, no card.** [Create an account](https://specstream.ai).

| Product | Call | Price |
| --- | --- | --- |
| [Search API](https://specstream.ai/search-api) | `GET /v1/web-search` | $5 per 1,000 searches, $1 per 1,000 on the fast tier |
| [Extract API](https://specstream.ai/extract-api) | `POST /v1/extract` | $0.80 per 1,000 pages |
| [Deep Search](https://specstream.ai/deep-search) | Ask in plain words, get every match in structured rows | 5¢, 15¢ or $1 a row |

**Connect an agent:** `https://api.specstream.ai/mcp` (Streamable HTTP). Setup for each client: [specstream.ai/docs/mcp](https://specstream.ai/docs/mcp).

## Flagship repos

| Repo | What is in it | Live |
| --- | --- | --- |
| [google-custom-search-replacement](https://github.com/Specstreamai/google-custom-search-replacement) | Google closes the Custom Search JSON API on January 1, 2027. Drop-in `/customsearch/v1` wrappers for Python, LangChain, TypeScript, Go and cURL, with a parity benchmark. $1 per 1,000 searches, against $5 per 1,000 at Google. | [Migration tool](https://specstream.ai/tools/google-cse-migrator) |
| [awesome-web-search-benchmarks](https://github.com/Specstreamai/awesome-web-search-benchmarks) | All 15 public web search, research and extraction benchmarks, with scores, prices and a runner that reproduces a comparison on any search API. | [Scores and method](https://specstream.ai/benchmarks) · [Raw traces](https://huggingface.co/datasets/SpecStreamAI/benchmark-results) |
| [specstream-agent-starters](https://github.com/Specstreamai/specstream-agent-starters) | Starters for the hosted remote MCP server at `https://api.specstream.ai/mcp`: Claude, Cursor, Windsurf, OpenAI Agents SDK, LangChain, CrewAI and Vercel AI SDK, plus an agent that pays per call in USDC on Base with x402. | [MCP setup](https://specstream.ai/docs/mcp) |
| [saas-ai-subprocessors-2026](https://github.com/Specstreamai/saas-ai-subprocessors-2026) | The GDPR sub-processor lists of 6,812 SaaS and AI companies. 1,946 name Anthropic and 1,836 name OpenAI. | [Sub-processor checker](https://specstream.ai/tools/subprocessor-checker) · [Dataset](https://huggingface.co/datasets/SpecStreamAI/saas-ai-subprocessors-2026) |
| [specstream-clay-templates](https://github.com/Specstreamai/specstream-clay-templates) | Copy-paste Clay HTTP API column templates: live web search at $1 per 1,000 searches and page extraction at $0.80 per 1,000 pages. | [Search API](https://specstream.ai/search-api) · [Extract API](https://specstream.ai/extract-api) |
| [wiki-binary-int8-bench](https://github.com/Specstreamai/wiki-binary-int8-bench) | 47 million Wikipedia vectors searched in 6 GB of RAM: binary Hamming on AVX-512 VPOPCNTDQ, then an int8 rescore from NVMe. Standalone C and Python. | [Paper](https://specstream.ai/blog/millisecond-semantic-retrieval-47m-wikipedia-6gb-ram) |

## Live datasets

Each page is a dataset we keep current, with a source URL on every row. The same request runs on a schedule as a monitor, hourly to yearly.

| Dataset | Rows today | Open sample |
| --- | --- | --- |
| [Companies using a technology](https://specstream.ai/data/companies-using) | 374,916 companies across 265 technologies | |
| [Companies adopting AI infrastructure](https://specstream.ai/data/ai-adoption) | 3,232 companies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/saas-ai-subprocessors-2026) |
| [Commercial building permits, $250K and up](https://specstream.ai/data/commercial-permits) | 77,107 permits | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-commercial-building-permits-2026) |
| [Funded startups on SEC Form D](https://specstream.ai/data/funded-startups) | 12,444 startups | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-sec-form-d-startup-funding-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-startup-funding-rounds) |
| [Enterprise e-commerce stores](https://specstream.ai/data/enterprise-stores) | 166,928 stores | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/enterprise-ecommerce-stores-tech-2026) |
| [H-1B sponsors and PERM employers](https://specstream.ai/data/h1b-sponsors) | 182,280 employers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-h1b-perm-visa-sponsors-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-h1b-perm-employers-sample) |
| [OSHA violations and penalties](https://specstream.ai/data/osha-violations) | 177,584 inspections | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-osha-safety-inspections-penalties-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/osha-workplace-citations-sample) |
| [SEC investment advisers by AUM](https://specstream.ai/data/ria-by-aum) | 18,156 advisers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/sec-investment-advisers) · [Kaggle](https://www.kaggle.com/datasets/specstream/sec-investment-advisers-sample) |
| [E-commerce brands by platform](https://specstream.ai/data/ecommerce-brands) | 898,095 brands | |

Row counts read on December 1, 2026. All datasets: [specstream.ai/data](https://specstream.ai/data) · [Hugging Face](https://huggingface.co/SpecStreamAI) · [Kaggle](https://www.kaggle.com/specstream)

## SDKs and plugins

| Install | For |
| --- | --- |
| `pip install specstream-client` | Python, plus the `specstream` command |
| `npm i @specstream/sdk` | TypeScript and Node |
| `npm i @specstream/ai-sdk` | Vercel AI SDK tools |
| `pip install langchain-specstream` | LangChain tools and a retriever |
| `pip install llama-index-tools-specstream` | LlamaIndex |
| `pip install crewai-specstream` | CrewAI |

Plugins for Claude Code, Cursor, VS Code and more, the n8n node and a GitHub Action are in [specstream/specstream-tools](https://github.com/specstream/specstream-tools). The organization is at [github.com/specstream](https://github.com/specstream).

[Website](https://specstream.ai) · [Docs](https://specstream.ai/docs) · [Pricing](https://specstream.ai/pricing) · [Benchmarks](https://specstream.ai/benchmarks) · [support@specstream.ai](mailto:support@specstream.ai)
