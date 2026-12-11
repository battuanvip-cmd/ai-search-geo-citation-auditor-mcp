# AI Search & GEO Citation Readiness Auditor (MCP + x402 + RapidAPI + n8n)

<!-- MEDIA_KIT_HERO_START -->
![AI Search & GEO Citation Auditor — 1600x1200 Banner](https://raw.githubusercontent.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/main/assets/banner_a_1600x1200.webp)

**Official Platform:** [https://ataflow-studio.pages.dev/en/](https://ataflow-studio.pages.dev/en/) | **60s Full HD Demo Video:** [Watch / Download MP4 (1080p)](https://github.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/releases/download/v1.0.0-media/ai-search-geo-citation-auditor_demo_60s.mp4)

### 60-Second Live Proof Demo (`JSON <50ms` · `MCP /mcp` · `x402 402->200` · `n8n`)

[![Watch 60s Full HD Product Demo](https://raw.githubusercontent.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/main/assets/demo_60s_poster.webp)](https://github.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/releases/download/v1.0.0-media/ai-search-geo-citation-auditor_demo_60s.mp4)

![6-Second Motion Preview](https://raw.githubusercontent.com/battuanvip-cmd/ai-search-geo-citation-auditor-mcp/main/assets/demo_preview_6s.gif)
<!-- MEDIA_KIT_HERO_END -->


Audit any public URL for **AI Search & Generative Engine Optimization (GEO)** citation readiness across **ChatGPT, Claude, Perplexity, and Google AI Overviews**.

> **Note:** This repository contains public documentation, OpenAPI 3.1 specifications, MCP Registry manifests, and a secret-free n8n workflow template pointing to hosted endpoints.

---

## Live Hosted Endpoints

| Rail | Endpoint / Listing | Pricing Model |
| :--- | :--- | :--- |
| **Apify Store (PPE)** | https://apify.com/AnhTuanAnh/ai-search-geo-citation-auditor-mcp | Pay-Per-Event (`geo-audit-completed`) |
| **Remote Streamable HTTP MCP** | `https://anhtuananh--ai-search-geo-citation-auditor-mcp.apify.actor/mcp` | Apify Standby MCP (`Actor.charge()`) |
| **Cloudflare x402 Gateway** | `https://ataflow-x402.pages.dev/v1/ai-search-geo-audit` | `$0.02` USDC on Base (`eip155:8453`) |
| **RapidAPI Hub** | https://rapidapi.com/Tu%E1%BA%A5n%C4%90%E1%BB%97Anh/api/ai-search-and-geo-citation-readiness-auditor | Free (`20/mo`), Pro (`$19/mo`), Ultra (`$49/mo`) |
| **ATA Flow Studio Hub** | https://ataflow-studio.pages.dev/en/ | Official ATA Flow Studio platform |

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

Configure your MCP client with:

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

### 2. HTTP / x402 Base USDC (`POST /v1/ai-search-geo-audit`)

```bash
curl -X POST https://ataflow-x402.pages.dev/v1/ai-search-geo-audit \
  -H "Content-Type: application/json" \
  -d '{"url":"https://ataflow-studio.pages.dev","deep":true}'
```

Unauthenticated requests respond with `HTTP 402` and a `PAYMENT-REQUIRED` header for Base EVM USDC (`eip155:8453`).

### 3. n8n Free Workflow Template

Import [`n8n_wo03_geo_audit_template.json`](./n8n_wo03_geo_audit_template.json) into n8n and bind your own RapidAPI Key or x402 header credential. No credentials are included in the template.

---

## Included Files

- `openapi.json` — OpenAPI 3.1 schema for the REST gateway
- `server.json` — Official MCP Registry manifest (`2025-12-11`)
- `smithery.yaml` — Smithery MCP manifest
- `glama.json` — Glama MCP server manifest
- `n8n_wo03_geo_audit_template.json` — Secret-free n8n workflow template

## License

MIT — see [`LICENSE`](./LICENSE).
