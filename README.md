# JenVid MCP Server

JenVid is an AI image, video and lip sync studio with a developer API and an MCP server. Prepaid credits, no subscription — the exact price is shown before every generation and failed generations are automatically refunded.

## Connect

Endpoint: https://jenvid.com/mcp (Streamable HTTP). Requests use an API key: `Authorization: Bearer $JENVID_API_KEY`; generation calls use your JenVid account credits. The 6 MCP tools are `list_models`, `get_model`, `generate`, `get_task`, `cancel_task`, and `get_balance`. See https://jenvid.com/docs/mcp for details.

## Links

- Website: https://jenvid.com
- API docs: https://jenvid.com/openapi.yaml
- MCP endpoint: https://jenvid.com/mcp
