# AI Search (GEO) Auditor & B2B Company Enricher — MCP & n8n Kit

Free starter templates, MCP client configurations, benchmark data, and automation playbooks for two production **pure-HTTP Apify Store Actors & Standby MCP Servers** built by [Zane L](https://apify.com/zane_l).

> **Note:** This repository contains documentation, benchmark summaries, MCP configs, and import-ready n8n workflows — no source code or API keys are included. Both tools run on Apify Cloud with zero headless Chrome, zero paid LLM keys, and **fair pay-per-event billing (`$0` on dead, invalid, or unreachable domains)**.

---

## Included Actors & Live Endpoints

| Tool | Best For | Apify Store | Standby MCP Endpoint | Pricing (`PAY_PER_EVENT`) |
| :--- | :--- | :--- | :--- | :--- |
| **SEO & AI Search (GEO) Auditor** | 4-pillar audit (Technical SEO, 19-bot AI Search/GEO matrix, CWV static, HTTP Security), verified broken links, white-label client reports & copy-paste `robots.txt` / `/llms.txt` / `JSON-LD` fixes | [Open on Apify](https://apify.com/zane_l/seo-geo-ai-visibility-auditor-mcp) | `https://mcp.apify.com/?tools=zane_l/seo-geo-ai-visibility-auditor-mcp` | `$8.00 / 1,000` (`$0.008` → `$0.0056` tiered, `$0` on errors) |
| **B2B Company Enricher** | Cloudflare-decoded & verified emails, paired executive LinkedIn profiles, live ATS jobs (Greenhouse/Lever/Ashby/Workable), 115+ tech stacks, EU Impressum/VAT, DNS email health & ICP scores | [Open on Apify](https://apify.com/zane_l/b2b-company-enricher-mcp) | `https://mcp.apify.com/?tools=zane_l/b2b-company-enricher-mcp` | `$7.00 / 1,000` (tiered discounts, `$0` on errors) |

---

## 10-Second MCP Setup (Claude Desktop, Cursor, Windsurf, VS Code, Claude Code)

Load **both companion Actors together** in one MCP connection (`mcp-configs/claude-cursor-combined.json`):

```json
{
  "mcpServers": {
    "agency-growth-stack": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=zane_l/seo-geo-ai-visibility-auditor-mcp,zane_l/b2b-company-enricher-mcp"
    }
  }
}
```

### Single-Tool Endpoints
- **SEO & GEO Auditor only:** `https://mcp.apify.com/?tools=zane_l/seo-geo-ai-visibility-auditor-mcp`
  - Tools: `audit_site_seo_and_geo`, `batch_audit_sites`, `generate_llms_txt`, `generate_client_audit_report`
- **B2B Company Enricher only:** `https://mcp.apify.com/?tools=zane_l/b2b-company-enricher-mcp`
  - Tools: `enrich_company_domain`, `batch_enrich_companies`

### Example Prompts to Try Right After Connecting
- *"Audit `stripe.com` for Technical SEO, AI Search (GEO) crawler access, and broken links — then return a white-label client Markdown report with copy-paste fixes."*
- *"Enrich `linear.app` and `posthog.com`: find active ATS open roles, tech stack, email infrastructure health, and cold-email-safe contacts."*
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

---

## Fair Billing & Compliance

- **Single custom billable event per Actor** (`site-audited` / `domain-enriched`) — charged **only** on successful reachable targets (`status === 'ok'`). Invalid, SSRF-blocked, and unreachable domains cost **`$0`**.
- **Public data only:** Reads only publicly accessible web pages, `robots.txt`, sitemaps, `/llms.txt`, `/.well-known/security.txt`, public ATS JSON feeds, and public DNS records. Respects site anti-bot protections, never bypasses authentication or paywalls, and enforces strict SSRF blocking on inputs, redirects, CSV fetches, and webhooks.

## License

MIT License — see [`LICENSE`](./LICENSE).
