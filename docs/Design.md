# Design — Seq MCP Server

## Overview

Seq MCP Server is a .NET 9 console application that exposes [Seq](https://datalust.co/seq) structured-log queries to AI assistants via the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). It communicates over **stdio** using JSON-RPC — there is no HTTP listener.

## Architecture

```
┌────────────┐  stdio/JSON-RPC  ┌────────────────┐  HTTP  ┌───────────┐
│ MCP Client │ ◄──────────────► │ Seq MCP Server │ ─────► │ Seq API   │
└────────────┘                  └────────────────┘        └───────────┘
```

The server is launched as a child process by an MCP-aware client (e.g., Claude Desktop). All MCP messages flow over stdin/stdout.

## Key Components

### MCP Tools (`src/SeqMcpServer/Mcp/SeqTools.cs`)

Three read-only tools are registered via `[McpServerTool]` attributes:

| Tool | Purpose |
|---|---|
| **SeqSearch** | Search historical events with a Seq filter expression. Returns up to 1 000 events. |
| **SeqWaitForEvents** | Stream live events for up to 5 seconds, returning a snapshot. |
| **SignalList** | List shared signals (saved searches) in Seq. |

### Services

- **`EnvironmentCredentialStore`** — Reads API keys from environment variables (`SEQ_API_KEY`, `SEQ_API_KEY_<WORKSPACE>`).
- **`SeqConnectionFactory`** — Creates `SeqConnection` instances per workspace using the credential store.

### Entry Point (`src/SeqMcpServer/Program.cs`)

1. Loads `.env` from the current directory or executable directory.
2. Validates `SEQ_SERVER_URL` and `SEQ_API_KEY` are set.
3. Configures Serilog to ship its own logs to the same Seq instance.
4. Registers services and starts the MCP server with `WithStdioServerTransport()`.
5. On startup, validates the connected Seq version is within the supported range.

## Configuration

| Variable | Required | Description |
|---|---|---|
| `SEQ_SERVER_URL` | Yes | URL of the Seq server (e.g., `http://localhost:5341`) |
| `SEQ_API_KEY` | Yes | Default API key for Seq |
| `SEQ_API_KEY_<WORKSPACE>` | No | Workspace-specific API key |

Configuration can also be supplied via `appsettings.json` (`Seq:ServerUrl`) or command-line arguments (`--Seq:ServerUrl=...`).

## Testing

- **Unit tests** — `EnvironmentCredentialStoreTests` verifies credential resolution logic.
- **Integration tests** — `McpToolsIntegrationTests` uses Testcontainers to spin up a real Seq instance and exercises all three tools end-to-end via the MCP client API.

## Dependencies

- **ModelContextProtocol** — C# MCP SDK (server + client)
- **Seq.Api** — Official Seq HTTP API client
- **Serilog.Sinks.Seq** — Ships server-side logs to Seq
- **Testcontainers** — Ephemeral Docker containers for integration tests
