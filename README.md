# US Federal Register Regulatory Intelligence & Diff Monitor MCP Server

[![AgentGrid US Federal Register MCP connector](https://glama.ai/mcp/connectors/actor.apify.agentgrid--us-federal-register-mcp/us-federal-register-regulatory-diff-and-monitor-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/actor.apify.agentgrid--us-federal-register-mcp/us-federal-register-regulatory-diff-and-monitor-mcp)

Hosted, zero-browser, read-only **Model Context Protocol (MCP)** server powered by the official **US Federal Register v1 API** (`federalregister.gov/api/v1`) for tracking rules, proposed rules, CFR references, open public comment deadlines, and zero-duplicate incremental diffs.

- **Apify Store Listing:** [https://apify.com/agentgrid/us-federal-register-mcp](https://apify.com/agentgrid/us-federal-register-mcp)
- **Hosted Endpoint:** `https://agentgrid--us-federal-register-mcp.apify.actor/mcp`
- **Free n8n Workflow Included:** [`n8n-template.json`](./n8n-template.json)

---

## Connect in 30 Seconds

### Claude Desktop / Cursor (`mcp.json`)
```json
{
  "mcpServers": {
    "us-federal-register": {
      "url": "https://agentgrid--us-federal-register-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### n8n / HTTP (`POST /mcp`)
Import [`n8n-template.json`](./n8n-template.json) or call the endpoint directly:
```bash
curl -X POST "https://agentgrid--us-federal-register-mcp.apify.actor/mcp" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_comment_deadlines","arguments":{"limit":5}}}'
```

---

## Available MCP Tools & Pricing

Pure Pay-Per-Event pricing on Apify Store (`$0.00` on invalid document numbers or upstream errors; Bronze 10% / Silver 20% / Gold 30% volume discounts):

| Tool | Description | Price / 1,000 |
| :--- | :--- | :---: |
| `search_federal_rules` | Search rules, proposed rules, notices & presidential documents | **$4.00** |
| `get_comment_deadlines` | Open public comment periods sorted by soonest `daysUntilCommentClose` | **$4.00** |
| `diff_new_publications` | Incremental monitor returning only unseen documents | **$5.00** |
| `summarize_regulatory_impact` | Single-doc brief with CFR citations, dockets, dates & PDF/HTML links | **$4.00** |

---

> **Note:** This repository provides the public MCP configuration, Smithery/Glama metadata, and free n8n workflow template pointing to the hosted `agentgrid` server on Apify Store. Proprietary server source code is not included here.

## License
MIT
