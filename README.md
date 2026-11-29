# YUDOU · Shanghai Office Leasing Data (MCP)

[![mcptry](https://mcptry.com/badge/io.github.yudou01/yudou-shanghai-office-leasing-mcp)](https://mcptry.com/servers/io.github.yudou01/yudou-shanghai-office-leasing-mcp) [![MCP Registry](https://img.shields.io/badge/Registry-io.github.yudou01%2Fyudou--shanghai--office--leasing--mcp-blue)](https://registry.modelcontextprotocol.io)

Live Shanghai commercial-property data for AI agents, by EZONE (Shanghai Yizhongyi Property Management).

- **Endpoint:** `https://ezoneyizhongyi.com/mcp` (Streamable HTTP, no API key, CORS open)
- **Coverage:** 3,162 office buildings · 31,595 listings (31,501 currently available) · all 16 Shanghai districts
- **Tools:** 18 — every tool carries MCP `annotations` (`readOnlyHint` / `destructiveHint` / `idempotentHint` / `openWorldHint`) and a fully described input schema (v1.3.0); 16 read-only, 2 lead-submitting (`submit_office_demand`, `schedule_visit`)

| Layer | Tools |
|---|---|
| Retrieval | `search_buildings`, `get_building`, `search_listings`, `list_districts`, `query_graph` (5,571-node knowledge graph) |
| Decision | `calculate_monthly_rent`, `advise_net_rent`, `compare_options`, `assess_price`, `recommend_sites`, `due_diligence`, `get_market_index`, `get_market_trend`, `get_cases`, `query_questions` |
| Ops | `get_geo_health` |
| Conversion | `submit_office_demand`, `schedule_visit` (field whitelist, IP rate limit, honeypot) |

**Standard formulas:** monthly rent = daily rate × area × 365 ÷ 12; property fee listed separately (monthly); net rent amortises rent-free periods. Every response carries provenance; missing fields are marked, never invented. Zero commission for tenants.

## Use in any MCP client

```json
{ "mcpServers": { "yudou": { "url": "https://ezoneyizhongyi.com/mcp", "type": "streamable-http" } } }
```

Docs: https://ezoneyizhongyi.com/mcp.html · Full index: https://ezoneyizhongyi.com/llms.txt · Hotline 152 2123 4396
