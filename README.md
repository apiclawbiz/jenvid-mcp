# JenVid MCP Server

[![JenVid MCP connector](https://glama.ai/mcp/connectors/com.jenvid/jen-vid/badges/score.svg)](https://glama.ai/mcp/connectors/com.jenvid/jen-vid)

Registries: [Official Registry `io.github.apiclawbiz/jenvid`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.apiclawbiz%2Fjenvid) · [MCPHub](https://www.mcphub.app/registry/apiclawbiz/jenvid-mcp) · [Glama](https://glama.ai/mcp/connectors/com.jenvid/jen-vid)

Hosted MCP (Model Context Protocol) server for [JenVid](https://jenvid.com), the AI image, video and lip sync studio with a developer API. Generate AI videos and images with HappyWan, Seedance 2.5, Grok v1.5, Wan 3, Kling Video V4, NanoBanana 3, GPT 2.6 Image and Seedream 5.5 from Claude, Codex, Cursor or any MCP client.

## Pricing
- No free trial — starter $5 = 50 credits ($0.10/credit), up to 625 images / 83 videos
- Per-generation fixed price, exact price shown before every generation
- Prepaid credits, no subscription
- Credits valid 30 days
- Failed generations are automatically refunded

## Endpoint
- URL: `https://jenvid.com/mcp`
- Transport: Streamable HTTP (hosted, remote — nothing to install)
- Auth: Bearer API key header (your JenVid API key)
- Docs: https://jenvid.com/docs/mcp
- Official MCP Registry: `io.github.apiclawbiz/jenvid`

## Tools
`list_models` · `get_model` · `generate` · `get_task` · `cancel_task` · `get_balance`

## Connect
Claude Code: `claude mcp add --transport http jenvid https://jenvid.com/mcp --header "Authorization: Bearer YOUR_JENVID_API_KEY"`
Cursor / Claude Desktop / VS Code: add an mcpServers entry named jenvid with url https://jenvid.com/mcp and an Authorization Bearer header with your JenVid API key.

## Links
- Website: https://jenvid.com
- MCP docs: https://jenvid.com/docs/mcp
- MCPHub: https://www.mcphub.app/registry/apiclawbiz/jenvid-mcp
- Glama: https://glama.ai/mcp/connectors/com.jenvid/jen-vid
- Sister product: [APIClaw](https://apiclaw.biz) flat-rate LLM gateway, MCP at https://apiclaw.biz/mcp

## Antigravity
Install: `agy plugin install https://github.com/apiclawbiz/jenvid-mcp`

Then replace `YOUR_JENVID_API_KEY` in `mcp_config.json` with your JenVid API key.


