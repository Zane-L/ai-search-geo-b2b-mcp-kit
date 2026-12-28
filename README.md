# AI Search (GEO), B2B Enricher & Shopify Price Radar — MCP & n8n Kit

Free starter templates, MCP client configurations, benchmark data, and automation playbooks for three production **pure-HTTP Apify Store Actors & Standby MCP Servers** built by [Zane L](https://apify.com/zane_l).

> **Companion Free Browser Resources (Zero Sign-Up):**
> - **[12 Free Browser Tools](https://zane-l.github.io/tools/)** — AI Search (`robots.txt`) checker, `/llms.txt` builder, JSON-LD generator, MCP config builder, Shopify margin & Section 321 tariff calculators, token cost calculator, and local CSV cleaner.
> - **[Quick Links Hub (`/go/`)](https://zane-l.github.io/go/)** — All free tools, Ko-fi packs, Apify MCPs & creator stack on one page.
> - **[Northstar Digital Press (`/books/`)](https://zane-l.github.io/books/)** — Two free playable 3×3 pure-logic mystery demos + 9 printable PDF puzzle editions.

> **Note:** This repository contains documentation, benchmark summaries, MCP configs, and import-ready n8n workflows — no source code or API keys are included. All three Actors run on Apify Cloud with zero headless Chrome, zero paid LLM keys, and **fair pay-per-event billing (`$0` on dead, invalid, or unreachable domains)**.

---

## Included Actors & Live Endpoints

| Tool | Actor ID / Build | Categories | Best For | Apify Store | Standby MCP Endpoint | Pricing (`PAY_PER_EVENT`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SEO & AI Search (GEO) Auditor** | `1EcsxJWVIfkOCQol8` · `2.0.2` | `SEO_TOOLS,AI,MCP_SERVERS` | 4-pillar audit (Technical SEO, 19-bot AI Search/GEO matrix, CWV static, HTTP Security), verified broken links, white-label client reports & copy-paste `robots.txt` / `/llms.txt` / `JSON-LD` fixes | [Open on Apify](https://apify.com/zane_l/seo-geo-ai-visibility-auditor-mcp) | `https://mcp.apify.com/?tools=zane_l/seo-geo-ai-visibility-auditor-mcp` | `$8.00 / 1,000` (`$0.008` → `$0.0056` tiered, `$0` on errors) |
| **B2B Company Enricher** | `V3lQdMGFfWieCsvcB` · `3.3.5` | `LEAD_GENERATION,AI,MCP_SERVERS` | Cloudflare-decoded & verified emails, paired executive LinkedIn profiles, live ATS jobs (Greenhouse/Lever/Ashby/Workable), 115+ tech stacks, EU Impressum/VAT, DNS email health & ICP scores | [Open on Apify](https://apify.com/zane_l/b2b-company-enricher-mcp) | `https://mcp.apify.com/?tools=zane_l/b2b-company-enricher-mcp` | `$7.00 / 1,000` (`$0.007` → `$0.0049` tiered, `$0` on errors) |
| **Shopify & DTC Store Price Change Radar** | `96GJojk7BbrkAQvH3` · `1.0.1` | `ECOMMERCE,AI,MCP_SERVERS` | Public `/products.json` catalog monitoring, min/median/max pricing, discount & stockout rates, 30+ app stacks & KV diff alerts (`265–421ms` AWS smoke tests) | [Open on Apify](https://apify.com/zane_l/shopify-dtc-store-price-radar-mcp) | `https://mcp.apify.com/?tools=zane_l/shopify-dtc-store-price-radar-mcp` | `$8.00 / 1,000` (`$0.008` → `$0.0056` tiered, `$0` on errors) |

### Verified Ready-to-Run Example Tasks (`/examples/`)

All six public example landing pages use Apify's canonical `/<actor-slug>/examples/<task-slug>` route (verified HTTP `200`):

- **B2B Company Enricher MCP** (`V3lQdMGFfWieCsvcB`):
  - [Shopify DTC Brand Lead Enricher](https://apify.com/zane_l/b2b-company-enricher-mcp/examples/shopify-dtc-brand-lead-enricher) (ID `J9FNU8tXGkxCzL2S4`)
  - [EU Impressum & VAT Director Extractor](https://apify.com/zane_l/b2b-company-enricher-mcp/examples/eu-impressum-vat-director-extractor) (ID `G6j22acjZS9f4qAvj`)
  - [Greenhouse & Ashby Hiring Radar](https://apify.com/zane_l/b2b-company-enricher-mcp/examples/greenhouse-ashby-hiring-radar) (ID `QxEy0QTjvTeBVoS9P`)
- **SEO & AI Search (GEO) Auditor MCP** (`1EcsxJWVIfkOCQol8`):
  - [ChatGPT & Perplexity robots.txt Checker](https://apify.com/zane_l/seo-geo-ai-visibility-auditor-mcp/examples/chatgpt-perplexity-robots-txt-checker) (ID `GQVr3YJPltX0mhJXR`)
  - [Free `/llms.txt` Draft Generator](https://apify.com/zane_l/seo-geo-ai-visibility-auditor-mcp/examples/free-llms-txt-draft-generator) (ID `ZqMtHbiMsXjXSDLBb`)
  - [Agency Broken-Link GEO Pitch Finder](https://apify.com/zane_l/seo-geo-ai-visibility-auditor-mcp/examples/agency-broken-link-geo-pitch-finder) (ID `OjebyseN0evy45gE2`)

---

## 10-Second MCP Setup (Claude Desktop, Cursor, Windsurf, VS Code, Claude Code)

Load **all three companion Actors together** in one MCP connection (`mcp-configs/claude-cursor-combined.json`):

```json
{
  "mcpServers": {
    "agency-growth-stack": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=zane_l/seo-geo-ai-visibility-auditor-mcp,zane_l/b2b-company-enricher-mcp,zane_l/shopify-dtc-store-price-radar-mcp"
    }
  }
}
```

### Single-Tool Endpoints
- **SEO & GEO Auditor only:** `https://mcp.apify.com/?tools=zane_l/seo-geo-ai-visibility-auditor-mcp`
  - Tools: `audit_site_seo_and_geo`, `batch_audit_sites`, `generate_llms_txt`, `generate_client_audit_report`
- **B2B Company Enricher only:** `https://mcp.apify.com/?tools=zane_l/b2b-company-enricher-mcp`
  - Tools: `enrich_company_domain`, `batch_enrich_companies`
- **Shopify & DTC Store Price Radar only:** `https://mcp.apify.com/?tools=zane_l/shopify-dtc-store-price-radar-mcp`
  - Checks public `/products.json` storefronts cleanly (`gymshark.com` `265ms`, `allbirds.com` `391ms`, `colourpop.com` `421ms` on AWS Standby `512MB`, `LIMITED_PERMISSIONS`).

### Example Prompts to Try Right After Connecting
- *"Audit `stripe.com` for Technical SEO, AI Search (GEO) crawler access, and broken links — then return a white-label client Markdown report with copy-paste fixes."*
- *"Enrich `linear.app` and `posthog.com`: find active ATS open roles, tech stack, email infrastructure health, and cold-email-safe contacts."*
- *"Analyze `allbirds.com` and `gymshark.com` with Shopify Price Radar: report median price, discount rate, stockout ratio, and detected storefront apps."*
- *"Audit `acme.com` for accidental ChatGPT/Perplexity blocks, and if it has actionable flaws, enrich its decision-makers and draft a personalized first-line email."*

---

## 3 Free Import-Ready n8n Workflow Templates

Import any JSON from [`workflows/`](./workflows/) directly into n8n (**Workflows → Import from File**), configure your Apify HTTP Header Auth credential (`Authorization: Bearer YOUR_APIFY_TOKEN`), and plug in your Google Sheet or Slack webhook:

1. [`workflows/n8n-01-weekly-b2b-hiring-tech-monitor.json`](./workflows/n8n-01-weekly-b2b-hiring-tech-monitor.json) — Weekly target-account monitor emitting only accounts with new hiring/tech triggers (`leadScore >= 50`) to Slack.
2. [`workflows/n8n-02-weekly-seo-geo-regression-monitor.json`](./workflows/n8n-02-weekly-seo-geo-regression-monitor.json) — Weekly client SEO & AI Search regression detector alerting Slack when `noindex`, blocked AI bots, or broken links appear.
3. [`workflows/n8n-03-combined-agency-outbound-pipeline.json`](./workflows/n8n-03-combined-agency-outbound-pipeline.json) — **Full 2-Step Agency Outbound Pipeline**: Audit prospects with SEO & GEO Auditor (`onlyActionableLeads: true`) → keep `agencyOpportunityScore >= 40` → enrich winning domains with B2B Company Enricher → merge verified `crmTargetEmail`, decision-makers, pitch hooks, and `/llms.txt` drafts ready for Instantly, Smartlead, HubSpot, or Slack.

---

## Real-World Benchmark Highlights

### 5,000-Website AI Search (GEO) Audit Benchmark
Tested across **5,000 diverse live domains** (SaaS, DTC e-commerce, EU/APAC/LatAm sites, `.edu`/`.gov`/`.org`, global SMBs, and YC startups):

| Finding (across `2,541` active, non-WAF sites) | Count / Result |
| :--- | :--- |
| **`/llms.txt` adoption** | `562 / 2,541` (**22.1%**); `/llms-full.txt`: `140` |
| **Accidental AI Search blocks** (blocking `OAI-SearchBot` / `PerplexityBot` while allowing Googlebot) | **`92` sites** |
| **Empty JS SPA shells** (`<65` visible words in raw HTML) | **`209` sites** |
| **Verified broken links** (`HEAD → GET Range` fallback, social/`/cdn-cgi/` excluded) | **`93` sites / `167` dead links** (`149` 404s, `18` 500s) |
| **Malformed JSON-LD syntax errors** | **`11` sites** |
| **`/.well-known/security.txt` present** | **`268` sites** |
| **Average pillar scores** | SEO **`84`** · GEO **`76`** · Perf (CWV static) **`75`** · Security **`61`** |
| **Throughput & memory** | `8.02` sites/sec (`623.3s` total) · flat `345–432 MB` RSS (peak `550.2 MB`) |
| **Self-validated generated fixes** | JSON-LD `2,541/2,541` · `/llms.txt` `1,979/1,979` · `robots.txt` `2,541/2,541` (**100%**) |

### 10,000-Domain B2B Company Enrichment Benchmark
Stress-tested across **10,000 real domains** spanning global SaaS, DTC e-commerce, EU DACH/FR/UK SMBs, regional ccTLDs, universities, agencies, inactive startups, and parked/adversarial domains:
- Flat, bounded memory footprint (`256 MB–512 MB` container ready).
- Zero schema violations, Cloudflare `[email protected]` XOR decoding, Sales-Safe CRM Guard blocking `security@`/`dpo@`/`legal@` traps, separated `inferredExecutiveEmails`, and DoH fallback with circuit-breaker protection.

### Shopify & DTC Store Price Change Radar Smoke Tests
AWS Standby `512MB` live checks (`LIMITED_PERMISSIONS`, pure HTTP `/products.json`):
- `gymshark.com` — `265ms`
- `allbirds.com` — `391ms`
- `colourpop.com` — `421ms`

---

## More from Zane AI Lab & Northstar Digital Press

- **[12 Free Browser Utilities](https://zane-l.github.io/tools/)** — Instant single-domain checks & unit-economics calculators (`robots.txt`, `/llms.txt`, JSON-LD, MCP config, Shopify margin, Section 321 tariffs, LLM token costs, CSV cleaner).
- **[Quick Links Hub (`/go/`)](https://zane-l.github.io/go/)** & **[Full Stack Hub (`/stack/`)](https://zane-l.github.io/stack/)** — Links, n8n/agency packs & creator tools.
- **[Northstar Digital Press (`/books/`)](https://zane-l.github.io/books/)** — Two free playable 3×3 logic-grid mystery demos and 9 printable PDF editions (adult & kids 8–12).

---

## Fair Billing & Compliance

- **Single custom billable event per Actor** (`site-audited` / `domain-enriched` / `store-analyzed`) — charged **only** on successful reachable targets (`status === 'ok'`). Invalid, SSRF-blocked, WAF-blocked, and unreachable domains cost **`$0`**.
- **Public data only:** Reads only publicly accessible web pages, `robots.txt`, sitemaps, `/llms.txt`, `/.well-known/security.txt`, public `/products.json` storefronts, public ATS JSON feeds, and public DNS records. Respects site anti-bot protections, never bypasses authentication or paywalls, and enforces strict SSRF blocking on inputs, redirects, CSV fetches, and webhooks.

## License

MIT License — see [`LICENSE`](./LICENSE).
