<div align="center">

<img src="logo.png" alt="IRNoti" width="96" height="96">

# IRNoti MCP Server

**SMS, OTP verification and business communication services for Iran, from inside your AI assistant**

[Website](https://irnoti.com/mcp-server) · [API docs](https://irnoti.com/docs) · [Get a key](https://irnoti.com/panel/api-keys) · [فارسی](README.fa.md)

</div>

This is the official remote MCP server of [IRNoti](https://irnoti.com). It is hosted by us, so **there is nothing to install**. This repository holds the connection guide and the server manifest (`server.json`), not the platform's source code.

| URL | Use |
|---|---|
| `https://irnoti.com/mcp` | Main server; sign in with OAuth or an API key |
| `https://irnoti.com/mcp/public` | No sign-in; documentation and guides only |

Transport: Streamable HTTP

## Quick start

1. Create a key in the [panel](https://irnoti.com/panel/api-keys). A **Sandbox** key is free and sends no real messages.
2. Add the server to your client.

### Claude Code

```bash
claude mcp add --transport http irnoti https://irnoti.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

### claude.ai

In Settings, under Connectors, add a custom connector with the URL `https://irnoti.com/mcp`. No key is needed: you sign in with your IRNoti account and choose what to allow.

### Cursor

`.cursor/mcp.json`:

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

### VS Code

`.vscode/mcp.json` (the key is asked for on connect and is not stored in the file):

```json
{
  "inputs": [
    { "type": "promptString", "id": "irnoti-key", "description": "IRNoti API key", "password": true }
  ],
  "servers": {
    "irnoti": {
      "type": "http",
      "url": "https://irnoti.com/mcp",
      "headers": { "Authorization": "Bearer ${input:irnoti-key}" }
    }
  }
}
```

### Claude Desktop

`claude_desktop_config.json` (requires Node.js):

```json
{
  "mcpServers": {
    "irnoti": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://irnoti.com/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## What to ask

- What is my account balance?
- Work out the cost of sending this text to 3 numbers, then send it once I confirm.
- Send a verification code to this number and tell me its status.
- Show my latest messages and their delivery status.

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

## Troubleshooting

| Problem | Fix |
|---|---|
| HTTP 401 | The key is missing, wrong or revoked. `/mcp` always answers 401 without sign-in. |
| HTTP 403 | The key lacks the required scope, or your IP is not on its allow-list. |
| Only the documentation tools work | Change the URL from `/mcp/public` to `/mcp` and add your key. |

## License

The contents of this repository are [MIT](LICENSE) licensed. The IRNoti name, logo and hosted service are not covered.
