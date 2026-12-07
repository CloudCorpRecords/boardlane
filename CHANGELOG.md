# Changelog

## 0.1.0 (2026-12-06)

- First release: a forwarding client for the hosted com.kanbanthing/kanban MCP server (v0.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `create_board`, `get_board`, `list_columns`, `list_cards`, `create_card`, `move_card`, `update_card`, `delete_card` — the full captured surface, 8 of 8 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `boardlane error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
