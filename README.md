# Y Combinator companies Scraper & Unofficial API (Python, Node.js, MCP)

[Run Y Combinator Companies Scraper - Founder & Contact Leads on Apify](https://apify.com/evpp/yc-companies) to export Y Combinator companies data as clean JSON, CSV, Excel, or an API feed. This repository is a developer quick-start kit with working Python and Node.js clients, an MCP configuration, a real sample dataset, and an n8n automation template.

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-orange)](https://apify.com/evpp/yc-companies)

[Open the documentation and crawlable sample explorer](https://intius.github.io/evp-labs-data-extractors/actors/yc-companies/) for quick inputs, integration links, real sample rows, and ready-made task examples.

## Why use this Y Combinator companies scraper?

- Export Y Combinator companies data without building or maintaining a custom scraper
- Get flat, schema documented JSON ready for analytics, lead generation, market research, and AI agents
- Run manually, on a schedule, through the Apify API, or through MCP compatible AI tools
- Use the included 25+ row sample dataset to prototype before running the live Actor

Built for VCs/accelerators benchmarking, B2B sales teams selling to startups, job seekers, market researchers.

## Quick start on Apify

Open [https://apify.com/evpp/yc-companies](https://apify.com/evpp/yc-companies) and use this input:

```json
{
  "query": "artificial intelligence",
  "status": "Active",
  "includeDetails": true,
  "enrichContacts": true,
  "maxItems": 10
}
```

## Python

```bash
pip install -r requirements.txt
export APIFY_TOKEN=your_apify_token
python python/run.py
```

On Windows PowerShell, use `$env:APIFY_TOKEN="your_apify_token"` instead of `export`.

## Node.js

```bash
npm install
export APIFY_TOKEN=your_apify_token
node node/run.mjs
```

## MCP and AI agents

Add the hosted Apify MCP server from `mcp-config.json` to your MCP client:

```json
{
  "mcpServers": {
    "apify": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=evpp/yc-companies"
    }
  }
}
```

Then ask your agent to run `evpp/yc-companies`, inspect the output schema, or export the latest dataset. The direct MCP URL is `https://mcp.apify.com/?tools=evpp/yc-companies`.

For multi-source public data agents, use the [EVP Public Data MCP server](https://github.com/intius/evp-public-data-mcp). It is published in the Official MCP Registry as `io.github.intius/evp-public-data-mcp` and is also available as a one-click Claude Desktop MCPB release.

## n8n automation

Import `n8n-workflow.json` into n8n, select your Apify credential, replace the webhook placeholder, and activate the schedule. The workflow runs the Actor every morning and posts fresh dataset items to your webhook.

## Output schema

| Field | Type | Description |
|---|---|---|
| `id` | integer | Internal YC company ID |
| `name` | string | Company name |
| `slug` | string | URL slug used on ycombinator.com |
| `url` | string | Company profile page on ycombinator.com |
| `website` | string | Company's own website |
| `logoUrl` | string | Small company logo image URL |
| `oneLiner` | string | One-line pitch from the YC directory |
| `longDescription` | string | Company description, trimmed to ~400 characters |
| `batch` | string | YC batch code (e.g. W25, S24, F26) |
| `status` | string | Lifecycle status: Active, Acquired, Public, or Inactive |
| `teamSize` | integer | Reported team size (omitted when YC lists none) |
| `industries` | string[] | YC industry categories |
| `tags` | string[] | Free-form technology/market tags |
| `regions` | string[] | Regions where the company operates / is based |
| `locations` | string[] | Cities / offices listed |
| `badges` | string[] | YC badges, e.g. isHiring, highlightWomen |
| `isHiring` | boolean | True when the company is flagged as hiring (badge or open job postings). Only present when true. |
| `jobsCount` | integer | Number of open job postings (includeDetails mode only) |
| `jobTitles` | string[] | Titles of open job postings, up to 10 (includeDetails mode only) |
| `founders` | string[] | Active founders as "Name (Role)" strings |
| `founderNames` | string[] | Active founder names extracted from the public YC company page |
| `founderTitles` | string[] | Active founder titles in the same order as founderNames when available |
| `founderLinkedinUrls` | string[] | Public founder LinkedIn profile URLs exposed on the YC company page |
| `founderXUrls` | string[] | Public founder X/Twitter profile URLs exposed on the YC company page |
| `yearFounded` | integer | Year the company was founded (includeDetails mode only) |
| `twitterUrl` | string | Company X/Twitter URL from YC or the company website |
| `linkedinUrl` | string | Company LinkedIn URL from YC or the company website |
| `githubUrl` | string | Company GitHub organization URL from YC or the company website |
| `contactEmails` | string[] | Public contact email addresses found on the company homepage or contact page |
| `careersUrl` | string | Company careers or jobs page discovered on the company website |
| `contactPageUrl` | string | Company contact or support page discovered on the company website |
| `searchQuery` | string | Search query that produced this item (only when a query filter was used) |

## Real sample output

The first sanitized row from the included sample dataset:

```json
{
  "id": 756,
  "name": "Numerion Labs",
  "slug": "numerion-labs",
  "url": "https://www.ycombinator.com/companies/numerion-labs",
  "website": "https://www.numerionlabs.ai",
  "logoUrl": "https://bookface-images.s3.amazonaws.com/small_logos/c3b218096497a702becc32895ca1b21c4cae78bd.png",
  "oneLiner": "Artificial intelligence for drug discovery.",
  "longDescription": "Numerion Labs is an AI-native company accelerating the discovery of life-saving medicines through the development and use of cutting-edge machine learning algorithms. The company unites computational chemistry, structural biology, and medicinal chemistry to pioneer the next generation of AI-driven drug discovery platforms.",
  "batch": "W15",
  "status": "Active",
  "teamSize": 67,
  "industries": [
    "Healthcare",
    "Drug Discovery and Delivery"
  ],
  "tags": [
    "AI-powered Drug Discovery",
    "Biotech",
    "Deep Learning",
    "Drug discovery",
    "Oncology"
  ],
  "regions": [
    "United States of America",
    "America / Canada",
    "Remote",
    "Partly Remote"
  ],
  "locations": [
    "San Francisco"
  ],
  "jobsCount": 0,
  "contactPageUrl": "https://numerionlabs.ai/contact-us/",
  "twitterUrl": "https://twitter.com/atomwiseinc",
  "linkedinUrl": "https://www.linkedin.com/company/atomwise/",
  "searchQuery": "artificial intelligence"
}
```

## Files in this kit

| File | Purpose |
|---|---|
| `python/run.py` | Working Python Apify API example |
| `node/run.mjs` | Working Node.js Apify API example |
| `mcp-config.json` | MCP server configuration for AI agents |
| `sample-output.json` | First five sanitized sample rows |
| `dataset-snapshot.csv` | 25+ row evaluation snapshot |
| `DATASET_CARD.md` | Dataset documentation and provenance |
| `n8n-workflow.json` | Scheduled n8n automation template |

## Fresh data

This repository contains a static evaluation sample. For current data, run the live Actor: https://apify.com/evpp/yc-companies

## Responsible use

The Actor reads public data from `ycombinator.com`. Review the source site's terms and applicable privacy rules before production use.
