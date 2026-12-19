# Wakato for Grok Build

Run your business from Grok Build: contacts, tables, documents, pages and websites, forms,
bookings, social posts, your shop and the Wakato Marketplace.

This plugin holds only a manifest, a logo and the address of Wakato's MCP server. It ships no
code, no hooks, no skills and no commands.

## What it connects to

| | |
| --- | --- |
| MCP server | `https://mcp.wakato.io/mcp` (Streamable HTTP) |
| Sign-in | Connect with Wakato: OAuth 2.1 with PKCE. Grok Build registers itself and opens Wakato's sign-in page in the browser. No keys or tokens to paste, nothing read from your machine. |
| Network | Only `mcp.wakato.io` and, for sign-in, `www.wakato.io` / `api.wakato.io` |

On Wakato's sign-in page you choose your whole account or some spaces, and what Grok Build may
do: everything, read only, or area by area. Buying with your saved card is off until you switch
it on, with a limit per purchase. Disconnect any time in Wakato (Backstage → Apps with access).

## Install

```bash
grok mcp add --transport http wakato https://mcp.wakato.io/mcp
```

Docs: https://www.wakato.io/developers/connect-ai-apps · Support: connect@wakato.io ·
Privacy: https://www.wakato.io/privacy · Terms: https://www.wakato.io/terms

## License

Proprietary, © Wakato Inc. You may install and use this plugin to connect to Wakato.
