# Installing EasyMCP

EasyMCP is a hosted remote MCP server for Shopify. There is nothing to install or run locally.

- Endpoint: `https://easymcp.net/mcp-shopify.ashx`
- Transport: Streamable HTTP
- Authentication: OAuth

## Steps for the user

1. Install the EasyMCP app from the Shopify App Store (30-day free trial, then $3.90 per month).
2. In ChatGPT: Plugins, Add, Add custom MCP server. Name `EasyMCP`, paste the endpoint, choose OAuth, tick "I understand and want to continue", then "Create as a plugin".
3. Click Connect EasyMCP, enter the store address (`your-store.myshopify.com`) and click Allow.
4. Test with: "With EasyMCP, list my themes."

Other MCP clients (Claude, Cursor) use the same endpoint with OAuth.

## Notes for agents

- Ask the user before changing or deleting anything. Deleted items cannot be restored.
- Theme edits go to a theme draft. The store owner publishes the theme in Shopify admin.

Setup guide: https://easymcp.net/setup
