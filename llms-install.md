# Install JenVid MCP

JenVid is a hosted remote MCP server — nothing to install or run locally.
Add this server to the MCP client config, replacing the placeholder with the user's JenVid API key from https://jenvid.com:

```json
{ "mcpServers": { "jenvid": { "url": "https://jenvid.com/mcp", "headers": { "Authorization": "Bearer YOUR_JENVID_API_KEY" } } } }
```

Tools: list_models, get_model, generate, get_task, cancel_task, get_balance. Docs: https://jenvid.com/docs/mcp
