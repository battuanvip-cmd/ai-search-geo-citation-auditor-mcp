# AI Search & GEO Citation Readiness Auditor (MCP + x402 + RapidAPI + n8n)

<!-- MEDIA_KIT_HERO_START -->
![AI Search & GEO Citation Auditor — 1600x1200 Banner](https://raw.githubusercontent.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/main/assets/banner_a_1600x1200.webp?v=v25)

**Official Platform:** [https://ataflow-studio.pages.dev/en/](https://ataflow-studio.pages.dev/en/) | **Full Engineering Docs:** [https://ataflow-studio.pages.dev/docs/ai-search-geo-citation-auditor/](https://ataflow-studio.pages.dev/docs/ai-search-geo-citation-auditor/) | **60s Full HD Demo Video:** [Watch / Download MP4 (1080p @ 60fps)](https://github.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/releases/download/v1.0.0-media/ai-search-geo-citation-auditor_demo_60s.mp4)

### 60-Second Live Proof Demo (`Sub-Second Edge Audit` · `842 B JSON` · `MCP /mcp` · `x402 $0.02` · `n8n`)

[![Watch 60s Full HD Product Demo](https://raw.githubusercontent.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/main/assets/demo_60s_poster.webp?v=v25)](https://github.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/releases/download/v1.0.0-media/ai-search-geo-citation-auditor_demo_60s.mp4)

![6-Second Motion Preview](https://raw.githubusercontent.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/main/assets/demo_preview_6s.gif?v=v25)
<!-- MEDIA_KIT_HERO_END -->

[![Glama MCP Server Score](https://glama.ai/mcp/servers/@battuanvip-cmd/ai-search-geo-citation-auditor-mcp/badges/score.svg)](https://glama.ai/mcp/servers/@battuanvip-cmd/ai-search-geo-citation-auditor-mcp)

Audit any public URL for **AI Search & Generative Engine Optimization (GEO)** citation readiness across **ChatGPT, Claude, Perplexity, and Google AI Overviews**.

> **Note:** This repository contains public documentation, OpenAPI 3.1 specifications, MCP Registry manifests, and a secret-free n8n workflow template pointing to hosted endpoints.

---

## Documentation & Live Directories

- **Full Product Docs & OpenAPI Guide:** https://ataflow-studio.pages.dev/docs/ai-search-geo-citation-auditor/
- **Remote MCP Setup Guide:** https://ataflow-studio.pages.dev/docs/ai-search-geo-citation-auditor/mcp/
- **Glama MCP Connector:** https://glama.ai/mcp/connectors/io.github.battuanvip-cmd/ai-search-geo-citation-auditor
- **Glama Server Listing:** https://glama.ai/mcp/servers/battuanvip-cmd/ai-search-geo-citation-auditor-mcp
- **Official MCP Registry ID:** `io.github.battuanvip-cmd/ai-search-geo-citation-auditor` (`v1.0.0`)

---

## Live Hosted Endpoints

| Rail | Endpoint / Listing | Pricing Model |
| :--- | :--- | :--- |
| **Apify Store (PPE)** | https://apify.com/AnhTuanAnh/ai-search-geo-citation-auditor-mcp | Pay-Per-Event (`geo-audit-completed`) |
| **Remote Streamable HTTP MCP** | `https://anhtuananh--ai-search-geo-citation-auditor-mcp.apify.actor/mcp` | Apify Standby MCP (`Actor.charge()`) |
| **RapidAPI Hub Gateway** | `https://ai-search-and-geo-citation-readiness-auditor.p.rapidapi.com/v1/ai-search-geo-audit` | Free (`20/mo`), Pro (`$19/mo`), Ultra (`$49/mo`) |
| **Cloudflare x402 Gateway** | `https://ataflow-x402.pages.dev/v1/ai-search-geo-audit` | `$0.02` USDC on Base (`eip155:8453`) |
| **ATA Flow Studio Platform** | https://ataflow-studio.pages.dev/en/ | Official ATA Flow Studio platform |

---

## What It Evaluates

1. **AI Crawler Access (`robots.txt`)**: Checks directives for `GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `CCBot`, and `OAI-SearchBot`.
2. **`/llms.txt` Discovery**: Verifies presence and structure of LLM-friendly index files.
3. **Structured Data (`JSON-LD`)**: Parses Schema.org JSON-LD blocks for entity clarity.
4. **Semantic HTML & Meta Signals**: Inspects canonical URL, `<title>`, meta description, OpenGraph tags, and heading hierarchy (`h1`–`h3`).
5. **Sitemap Coverage (`sitemap.xml`)**: Verifies XML sitemap availability.

Returns a compact `< 8 KB` JSON payload containing `geoScore` (`0–100`), `grade` (`A–F`), `signals`, and prioritized remediation steps.

---

## Quick Usage

### 1. Remote MCP Client (`streamable-http`)

Configure your MCP client with your Apify API Token (see [Remote MCP Setup Docs](https://ataflow-studio.pages.dev/docs/ai-search-geo-citation-auditor/mcp/)):

```json
{
  "mcpServers": {
    "ai-search-geo-citation-auditor": {
      "url": "https://anhtuananh--ai-search-geo-citation-auditor-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

### 2. RapidAPI Hub (`X-RapidAPI-Key` + `X-RapidAPI-Host`)

Subscribe via [RapidAPI Hub](https://rapidapi.com/Tu%E1%BA%A5n%C4%90%E1%BB%97Anh/api/ai-search-and-geo-citation-readiness-auditor) (Free 20/mo tier available) and send requests to the RapidAPI proxy host:

```bash
curl -X POST https://ai-search-and-geo-citation-readiness-auditor.p.rapidapi.com/v1/ai-search-geo-audit \
  -H "Content-Type: application/json" \
  -H "X-RapidAPI-Key: <YOUR_RAPIDAPI_KEY>" \
  -H "X-RapidAPI-Host: ai-search-and-geo-citation-readiness-auditor.p.rapidapi.com" \
  -d '{"url":"https://ataflow-studio.pages.dev/en/","deep":true}'
```

### 3. Cloudflare x402 Base USDC (`PAYMENT-SIGNATURE`)

For autonomous AI agents without API keys, send an unauthenticated `POST` request to `https://ataflow-x402.pages.dev/v1/ai-search-geo-audit`. The edge gateway returns `HTTP 402` with a `PAYMENT-REQUIRED` challenge for `$0.02` USDC on Base (`eip155:8453`, `amount: "20000"`); retry with `PAYMENT-SIGNATURE`:

```bash
curl -i -X POST https://ataflow-x402.pages.dev/v1/ai-search-geo-audit \
  -H "Content-Type: application/json" \
  -d '{"url":"https://ataflow-studio.pages.dev/en/","deep":true}'
```

### 4. n8n Free Workflow Template

Import [`n8n_wo03_geo_audit_template.json`](./n8n_wo03_geo_audit_template.json) into n8n (`n8n Form Trigger` → public URL guard → `httpBearerAuth` Apify Sync Run with retries & `continueErrorOutput` → score threshold `If` → `Form Completion` report). No credentials or secrets are embedded in the file. See full [n8n Docs](https://ataflow-studio.pages.dev/docs/ai-search-geo-citation-auditor/n8n/).

---

## Included Files

- `openapi.json` — OpenAPI 3.1 schema for the REST gateway
- `server.json` — Official MCP Registry manifest (`2025-12-11`)
- `smithery.yaml` — Smithery MCP manifest
- `glama.json` — Glama MCP server manifest
- `n8n_wo03_geo_audit_template.json` — Secret-free n8n Form Trigger + Form Completion workflow template

## License

MIT — see [`LICENSE`](./LICENSE).
