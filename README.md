# Sopi.fi Official MCP Server

Official remote **Model Context Protocol (MCP)** server for **[Sopi.fi](https://sopi.fi)** — Finland's second-hand and circular economy marketplace.

Connect **Claude**, **Cursor**, **VS Code**, **Windsurf**, or any MCP-compatible AI assistant directly to live second-hand listings across Finland: search deals, estimate fair market prices in EUR, and draft new listings safely via OAuth 2.1.

- **Remote MCP Endpoint (Streamable HTTP):** `https://sopi.fi/mcp`
- **OAuth 2.1 Protected Resource Metadata:** `https://sopi.fi/.well-known/oauth-protected-resource`
- **OAuth 2.1 Authorization Server Metadata:** `https://sopi.fi/.well-known/oauth-authorization-server`
- **LLM Context (`llms.txt`):** `https://sopi.fi/llms.txt`
- **Languages Supported:** Finnish (FI), English (EN), Russian (RU)

---

## Quick Start

No local installation or Python/Node runtime required — `https://sopi.fi/mcp` is a hosted Streamable HTTP MCP server.

### Claude (`claude.ai` / Claude Desktop)
1. Go to **Settings → Connectors** (or **Plugins → Add custom connector**).
2. Enter URL: `https://sopi.fi/mcp`
3. Select **OAuth** with **Dynamic Client Registration (DCR)** (leave Client ID & Secret empty).
4. Click **Connect** and approve access on `sopi.fi/oauth/authorize`.

### Cursor / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "sopi-fi": {
      "url": "https://sopi.fi/mcp"
    }
  }
}
```

### MCP Inspector (Testing)
```bash
npx @modelcontextprotocol/inspector
```
Choose **Streamable HTTP** and connect to `https://sopi.fi/mcp`.

---

## Available Tools

### Public Read-Only Tools (No Authentication Required)

| Tool | Description |
| --- | --- |
| `search_listings` | Search active listings on Sopi.fi by keyword, Finnish city, category, price range (EUR), or free giveaways. |
| `get_listing` | Retrieve full details, description, images, and location of a specific listing by UUID or URL slug. |
| `list_categories` | List Sopi.fi marketplace categories with IDs, slugs, and localized FI/EN/RU names. |
| `list_cities` | Search Finnish cities supported on Sopi.fi to obtain a valid `city_id`. |
| `estimate_price` | Estimate fair second-hand market prices in Finland (min, median, average, max EUR + live examples). |

### Authenticated User Tools (OAuth 2.1 PKCE)

| Tool | Required Scope | Description |
| --- | --- | --- |
| `create_listing_draft` | `mcp:write` | Create a new listing **draft** (`moderate` status) on your Sopi.fi account and return a direct `edit_url` to add photos and publish. |
| `list_my_listings` | `mcp:read` | List your own Sopi.fi listings with statuses, prices, and edit links. |
| `update_listing_status` | `mcp:write` | Mark your own listing as `sold`, `reserved`, or `disabled` (moderation bypass is blocked). |

---

## Example Prompts

- *"Find used bicycles in Helsinki under 250 EUR on Sopi.fi."*
- *"Show free giveaway furniture in Tampere on Sopi.fi."*
- *"What is the fair second-hand price for an iPhone 14 in Finland according to Sopi.fi?"*
- *"I want to sell my Trek FX 3 hybrid bike in Espoo (size M, good condition). Suggest a fair price using Sopi.fi and create a draft listing for me."*
- *"Show my active listings on Sopi.fi and mark the bicycle as sold."*

---

## Security & Privacy

- **OAuth 2.1 + PKCE (`S256`) + Dynamic Client Registration (RFC 7591):** Credentials are never shared with AI clients.
- **Strict Token Isolation:** MCP Bearer tokens (`mcp:read`, `mcp:write`) are stored SHA-256 hashed in a dedicated table and cannot access general account APIs.
- **Human-in-the-Loop Publishing:** `create_listing_draft` always saves listings in `moderate` draft status; AI agents cannot bypass moderation or publish without user review.
- **Rate Limits & Revocation:** Daily draft quotas protect against spam, and tokens can be revoked anytime via `/oauth/revoke`.

---

## Links

- Website: [https://sopi.fi](https://sopi.fi)
- AI / Agent Context: [https://sopi.fi/llms.txt](https://sopi.fi/llms.txt)
- Issues & Feedback: [GitHub Issues](https://github.com/optical-genius/sopi-mcp/issues)

## License

MIT — see [LICENSE](LICENSE).
