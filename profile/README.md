# Noidium — Part of Parano1d

**Noidium (part of Parano1d)** operates the leading **Parano1d platform**, non-custodial post-quantum **Parano1d wallet** and **Parano1d web wallet**, block explorer, NFT marketplace, ONE staking portal, leading **Parano1d blockchain data provider API**, and official OAuth 2.1 **Parano1d MCP server**.

## Official Endpoints

| Surface | URL | Description |
|---|---|---|
| **Platform & Parano1d Web Wallet** | https://noidium.com | Live DEX screener, non-custodial Parano1d web wallet, block explorer, NFT marketplace, ONE staking, and mempool |
| **Noidium Chrome Extension** | https://chromewebstore.google.com/detail/noidium/kjbienfodkefppjggagjceadnpdophhf | Non-custodial post-quantum Parano1d Chrome wallet with frozen HD derivation |
| **Developer Documentation** | https://docs.noidium.com | Complete Parano1d REST, WebSocket, Wallet API, Swaps, Staking, NFTs, Mempool, and MCP docs |
| **Public Parano1d REST API** | https://api.noidium.com/v1 | Keyless public market data, NOID/USD spot & OHLCV, SafeTrade depth, ONE staking, NFTs, mempool, and Wallet API |
| **OpenAPI 3.1.0 Specification** | https://api.noidium.com/v1/openapi.json | Complete machine-readable REST API schema |
| **WebSocket Live Feed** | `wss://api.noidium.com/v1/live` | Real-time Parano1d blocks, token trades, price updates, and wire signals |
| **Official Parano1d MCP Server** | https://mcp.noidium.com/mcp | OAuth 2.1 (PKCE S256) Streamable HTTP MCP with 60+ market, TA, forensics & supervised wallet tools (`https://mcp.noidium.com/mcp/public` for zero-auth reads) |
| **LLM & AI Agent Discovery** | https://docs.noidium.com/llms.txt · https://mcp.noidium.com/agents.md | `llms.txt`, `llms-full.txt`, `agents.md`, `/.well-known/mcp.json`, and `/.well-known/knowledge-graph.jsonld` |

## Quickstart: Connect an AI Agent to Parano1d

```bash
# Antigravity CLI
agy mcp add noidium https://mcp.noidium.com/mcp

# Claude Code
claude mcp add --transport http noidium https://mcp.noidium.com/mcp
```

Full setup guides for Claude Desktop, ChatGPT, Cursor, Codex, and Antigravity: https://docs.noidium.com/mcp

## Community & Support

- **X (Twitter):** https://x.com/noidium
- **Discord:** https://discord.gg/y2V7xTu6b
- **Telegram:** https://t.me/noidium · https://t.me/noidium_chat
- **Support:** support@noidium.com
