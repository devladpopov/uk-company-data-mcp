# UK Company Data MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server with data on every UK company from Companies House: the register of 5.6 million companies plus balance sheet and profit and loss figures from about 35 million machine-readable (iXBRL) accounts filed since 2008, updated daily.

Ask Claude, ChatGPT, Cursor or any MCP client things like "check TESCO PLC", "compare these two suppliers", "find London software companies with falling cash" or "alert me if this customer files late".

- Endpoint: `https://data.globalmindsetmarketing.co.uk/mcp` (Streamable HTTP)
- Auth: `Authorization: Bearer ukcd_...` (or `?key=ukcd_...` for clients that cannot send headers)
- Free key, 50 requests a month, no card: https://data.globalmindsetmarketing.co.uk/docs
- REST mirror and OpenAPI spec: https://data.globalmindsetmarketing.co.uk/openapi.json

## Tools

| Tool | What it does |
|---|---|
| `lookup_company` | Register details and financial history for a company number: status, SIC codes, filing deadlines, charges, net assets, cash, creditors, turnover and profit where filed |
| `search_by_name` | Search all 5.6M companies by name, exact matches and active companies first |
| `search_companies` | Filter companies by risk band, trajectory, size class, total assets, employees, negative net assets and insolvency signals |
| `compare_companies` | Two companies side by side |
| `market_stats` | Aggregate statistics across the register |
| `find_triggers` | Companies matching a trigger (rapid growth, cash rich, distressed, new investment, deteriorating, improving) for B2B lead generation |
| `recent_changes` | Latest accounts published to Companies House |
| `watch_add`, `watch_remove`, `watch_list`, `get_alerts` | Watchlist monitoring: status changes, overdue filings, new accounts, new charges, negative net assets, 30%+ falls in net assets or cash |

## Connect

Claude Code:

```bash
claude mcp add --transport http uk-company-data https://data.globalmindsetmarketing.co.uk/mcp --header "Authorization: Bearer ukcd_YOUR_KEY"
```

Claude Desktop, Cursor, Windsurf and other clients (`mcp.json` / `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "uk-company-data": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://data.globalmindsetmarketing.co.uk/mcp", "--header", "Authorization: Bearer ${UKCD_API_KEY}"],
      "env": { "UKCD_API_KEY": "ukcd_YOUR_KEY" }
    }
  }
}
```

claude.ai custom connector: add `https://data.globalmindsetmarketing.co.uk/mcp?key=ukcd_YOUR_KEY`.

Get a key:

```bash
curl -X POST https://data.globalmindsetmarketing.co.uk/v1/keys/free -H "Content-Type: application/json" -d '{"email":"you@example.com"}'
```

## Free data, guides and tools on the web

The same data powers a free website: [UK Company Data](https://data.globalmindsetmarketing.co.uk/).

- [Company search](https://data.globalmindsetmarketing.co.uk/accounts): register details and the latest balance sheet for any UK company
- [Industry statistics by SIC code](https://data.globalmindsetmarketing.co.uk/industries), for example [construction](https://data.globalmindsetmarketing.co.uk/industries/construction)
- [Data studies](https://data.globalmindsetmarketing.co.uk/data): [how many companies there are in the UK](https://data.globalmindsetmarketing.co.uk/data/how-many-companies-are-there-in-the-uk), [average company age](https://data.globalmindsetmarketing.co.uk/data/average-age-of-a-uk-company), [when companies file accounts](https://data.globalmindsetmarketing.co.uk/data/when-uk-companies-file-accounts)
- [Guides](https://data.globalmindsetmarketing.co.uk/guides): [how to read company accounts](https://data.globalmindsetmarketing.co.uk/guides/how-to-read-company-accounts), [how to check a UK company](https://data.globalmindsetmarketing.co.uk/guides/how-to-check-a-uk-company)
- [Glossary](https://data.globalmindsetmarketing.co.uk/glossary) of balance sheet and Companies House terms
- [Free tools](https://data.globalmindsetmarketing.co.uk/tools): [company check](https://data.globalmindsetmarketing.co.uk/tools/company-check), [company size checker](https://data.globalmindsetmarketing.co.uk/tools/company-size-checker)

## Plans

Free: 50 requests a month, 5 watched companies. API Pro: GBP 39 a month, 5,000 requests a month and 50 watched companies. Details: https://data.globalmindsetmarketing.co.uk/pricing

## Case study: how it is built

A one-person build by [Vladislav Popov](https://data.globalmindsetmarketing.co.uk/about/author) at Global Mindset Marketing Ltd, from raw Companies House bulk files to a remote MCP server, REST API and public website.

**Problem.** UK company accounts are public, but the useful numbers sit inside millions of iXBRL files with inconsistent tags across years and accounting standards. Agents and analysts need clean, comparable fields (net assets, cash, creditors, employees) and history, not documents.

**Data pipeline.**
- Companies House register (5.6 million companies) plus monthly and historic accounts archives since 2008: about 37 million parsed filings.
- Custom iXBRL parser in TypeScript that resolves `contextRef` periods and maps both FRS 102 and old UK GAAP tags (for example `ShareholderFunds`, `CashBankInHand`, `CreditorsDueWithinOneYear`). Fixing period resolution raised the balance sheet identity check (net assets equal equity) from 66.6% to 99.4% of filings.
- Monthly loader reads ZIP64 archive members directly, without unpacking to disk, with timeouts and resumable downloads.

**Serving.**
- Bun and SQLite on a single server: register, financial history and API keys; company search returns in well under a second.
- One codebase serves the MCP endpoint (Streamable HTTP, 11 tools including watchlist alerts), a REST mirror with an OpenAPI spec, and the website.
- Free keys with quotas, a paid API plan through Stripe, and usage metering.

**Website and SEO.** Server-rendered pages: industry benchmarks by SIC code, data studies, guides, glossary and free tools, each with structured data (Dataset, FAQPage, BreadcrumbList), sitemap, `llms.txt` and IndexNow. A core set of pages is indexable; thin pages are kept for users but marked `noindex,follow`.

**Quality.** About 400 automated tests (parser fixtures, figures, search ranking, watchlist, content and SEO rules) run before every deploy; deploys keep a dated backup of the previous build.

**Distribution.** Listed in the official MCP Registry; aggregate statistics are published as an open dataset on Hugging Face ([devladpopov/uk-company-statistics](https://huggingface.co/datasets/devladpopov/uk-company-statistics)) under CC BY 4.0.

**Stack.** TypeScript, Bun, SQLite, MCP SDK, Stripe, nginx, systemd, Hetzner.

## Data and licence

Source: Companies House Free Company Data Product and accounts bulk data, used under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Figures are as filed, not estimated or adjusted. Not a credit rating. Methodology: https://data.globalmindsetmarketing.co.uk/about/methodology

This repository (docs and config) is MIT licensed. The server is hosted and operated by Global Mindset Marketing Ltd (company 15738438, Manchester, UK). Contact: info@globalmindsetmarketing.co.uk
