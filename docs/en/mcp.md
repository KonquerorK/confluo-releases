# MCP (Model Context Protocol)

Confluo works both ways:

1. **MCP client**: it connects to MCP servers to give new tools to the Code mode agent.
2. **stdio MCP server**: it exposes its own tools to other clients (Claude Desktop, IDEs, agents).

## MCP client: adding a server

**Settings → MCP**. Servers are stored in `<data>/mcp_servers.json`.

- Fields: identifier, command and arguments (local stdio server) or URL (according to the supported transport), optional environment variables.
- Secrets must never appear in logs; tool outputs remain untrusted data.
- Tools exposed to the agent are prefixed `mcp__<server>__<tool>` and follow the current permission mode (approval asked in Manual, Accept edits and Auto; forbidden in Plan).
- A Test button checks the connection and tool list.
- Server errors are isolated: an unavailable server does not prevent the agent from working.

## Confluo MCP server (stdio)

The CLI exposes `confluo mcp`: MCP JSON-RPC 2.0 protocol, one message per line on stdin/stdout; logs go to stderr (stdout is reserved for the protocol).

Exposed tools:

- `list_models`: available models with capabilities;
- `chat`: sends a prompt to a model (`prompt`, optional `model`, optional `system`);
- `list_conversations`: stored history with optional full-text search;
- `get_conversation`: conversation as Markdown (active branch).

Example client configuration:

```json
{
  "mcpServers": {
    "confluo": {
      "command": "confluo",
      "args": ["mcp"]
    }
  }
}
```

The server inherits Confluo's data folder (or `CONFLUO_DATA_DIR`). API keys stay in the keyring and never transit in MCP messages.
