# IRNoti MCP Server

SMS, OTP verification and business communication services for Iran, from inside your AI assistant. [فارسی](README.md)

This is the official remote MCP server of [IRNoti](https://irnoti.com). It is hosted by us, so **there is nothing to install**. This repository holds the connection guide and the server manifest (`server.json`), not the platform's source code.

| URL | Use |
|---|---|
| `https://irnoti.com/mcp` | Main server; sign in with OAuth or an API key |
| `https://irnoti.com/mcp/public` | No sign-in; documentation and guides only |

Transport: Streamable HTTP

## Quick start

1. Create a key in the [panel](https://irnoti.com/panel/api-keys). A **Sandbox** key is free and sends no real messages.
2. Add the server to your client.

**Claude Code**

```bash
claude mcp add --transport http irnoti https://irnoti.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

**claude.ai**: add a custom connector with the URL `https://irnoti.com/mcp` and sign in with your IRNoti account.

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "irnoti": {
      "url": "https://irnoti.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

VS Code and Claude Desktop examples are in the [Persian README](README.md#vs-code).

## Tools

⚠️ marks tools that change something or may cost money.

| Tool | What it does |
|---|---|
| `get_balance` | Wallet balance and SMS credit |
| `list_sender_lines` | Lines you can send from |
| `quote_sms` | Price a message without sending it |
| `send_sms` ⚠️ | Send an SMS, up to 100 recipients per call |
| `send_pattern_sms` ⚠️ | Send an approved template to one number |
| `list_messages`, `get_message` | Sent messages and delivery status |
| `send_otp` ⚠️ | Create and send a verification code |
| `get_otp_session` | Status of a verification session |
| `cancel_otp` ⚠️ | Cancel an unverified session |
| `list_api_services`, `search_api_operations`, `describe_api_operation` | Discover other services (VoIP, email, bots, push, contacts and more) |
| `call_api_operation` ⚠️ | Run an operation; any change requires `confirm` |
| `list_api_endpoints`, `get_api_endpoint` | API reference |
| `find_roadmap`, `get_roadmap` | Step-by-step guides |
| `get_site_summary` | Overview of the services |

## Cost and security

The MCP server is free; real sends are charged to your account at the usual rates. Your key's scopes, IP allow-list, identity verification and rate limits apply exactly as they do in the API. Never put a key in a chat or a public repository.

## License

The contents of this repository are [MIT](LICENSE) licensed. The IRNoti name, logo and hosted service are not covered.
