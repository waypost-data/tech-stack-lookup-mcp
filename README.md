# Website Tech Stack Lookup MCP: what is a website built with?

An MCP (Model Context Protocol) tool your AI assistant can call to see what any website is built with: a BuiltWith and Wappalyzer alternative made for agents. Give it a list of domains; for each site it returns:

- **summary fields**: CMS and site builder (WordPress, Wix, Squarespace, Webflow, GoDaddy...), page builder (Elementor, Divi...), ecommerce platform (Shopify, WooCommerce, BigCommerce, Magento...), hosting, CDN, DNS host and email provider (Google Workspace, Microsoft 365...);
- **lists**: analytics, ad pixels, tag managers, chat, payments, email marketing, booking, reviews, cookie consent and frameworks;
- **every technology found** (over 450 known, in more than 40 categories), each with its category, confidence, version when the page shows it, and the evidence: script, HTML, header, cookie name, the site's own Google Tag Manager container, or a DNS record.

The same flat JSON row for every site, so agents and spreadsheets can filter on it: "which of these sites run Shopify", "which use Klaviyo but no reviews app", "which are still on Wix".

It runs on Apify, so there is nothing to install or host: connect once, sign in to Apify, and pay per website.

## Price

| What | Price |
|---|---|
| Website whose own page shows its technology | $1.50 per 1,000 ($0.0015 each) |
| Everything else: server or DNS details only, nothing found, social or Google pages, dead, blocked or parked sites | free; no start fee |

Example: 2,000 store domains where 1,800 show their stack cost $2.70. Apify's free plan includes monthly credit to try it (up to 25 websites per run).

## Connect

```
https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup
```

On first connection your client opens a browser to sign in to Apify (OAuth). Clients without OAuth can send your Apify API token instead: `Authorization: Bearer <APIFY_TOKEN>`.

### Claude (claude.ai and Claude Desktop)
Settings → Connectors → **Add custom connector** → paste the URL above.

### Claude Code
```bash
claude mcp add --transport http tech-stack "https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup"
```

### Cursor (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "tech-stack": { "url": "https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup" } } }
```

### VS Code (`.vscode/mcp.json`)
```json
{ "servers": { "tech-stack": { "type": "http", "url": "https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup" } } }
```

More client examples are in [`examples/`](examples/).

## Example prompts

- "Which of these 200 domains run Shopify, and which email marketing tool does each use?"
- "Find the sites in this list that are still on Wix, Squarespace or GoDaddy's builder."
- "What is stripe.com built with? Include hosting, CDN and analytics."
- "Which of these competitors use Google Workspace and which use Microsoft 365?"
- "For these 50 stores, list the review apps and ad pixels each one has."

## Tool and inputs

`waypost-data--tech-stack-lookup`:
- `domains`: websites, one per entry (bare domains or URLs), up to 50,000 per run
- `deepScan`: also read up to two more pages per site (shop, booking, contact or careers page)
- `dnsLookups`: email provider, DNS host, email sending services and verified services (on by default)

One row per website. Full documentation and sample output: https://apify.com/waypost-data/tech-stack-lookup

## How it works

It reads each site's homepage (three pages with deep scan) as the server sends it, plus the site's own public Google Tag Manager container and public DNS records, and matches each tool's own script addresses, file paths, headers and cookie names. It follows robots.txt (crawler name `WaypostTechLookup`), makes one request at a time per site, never logs in, never retries a refusal, and never reads social-network, directory or Google pages. In our check on 300 websites it found Shopify, Squarespace, Wix and WordPress sites against independent evidence 113 times out of 114, with no site named as the wrong platform.

## Data policy

Company technology data only: no email addresses, phone numbers or names of people. Site owners who want their domain left out can write to support@waypostdata.com.

## More from Waypost Data

B2B data tools over MCP: business emails and phones from websites, US leads by industry and city, businesses without websites, company data and brand visibility in AI. See https://github.com/waypost-data/business-leads-mcp

Website: https://waypostdata.com · Apify: https://apify.com/waypost-data · Support: support@waypostdata.com

This repository holds documentation and connection examples only. The tool is hosted on Apify.
