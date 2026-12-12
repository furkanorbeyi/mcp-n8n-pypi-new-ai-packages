# PyPI Newest Python & AI Packages RSS Monitor — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://pypi.org/rss/packages.xml` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/pypi-new-ai-packages
- **Apify Actor ID:** `furkan_orbeyi/pypi-new-ai-packages`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-pypi-new-ai-packages": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/pypi-new-ai-packages"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "cooldown-exempt added to PyPI",
  "link": "https://pypi.org/project/cooldown-exempt/",
  "updated": "Sat, 12 Dec 2026 21:20:11 GMT",
  "summary": "Find security fixes your uv dependency cooldown is hiding and propose the narrowest exclude-newer-package exemption for each",
  "_sourceUrl": "https://pypi.org/rss/packages.xml",
  "_extractedAt": "2026-12-12T21:21:45.028Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~pypi-new-ai-packages/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
