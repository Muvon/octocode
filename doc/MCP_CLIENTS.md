# MCP Client Setup Guide

Complete setup instructions for connecting Octocode to popular AI assistants via the Model Context Protocol (MCP).

## What You Get

When connected, your AI assistant can:
- **Search code by meaning** — "Find authentication code" returns relevant functions, not just keyword matches
- **Navigate dependencies** — "What files depend on payment.rs?" is answered from a graph of files and symbols
- **View code structure** — Extract signatures, classes, and imports without reading entire files
- **Search by pattern** — Find `.unwrap()` calls, `new` instantiations, specific AST patterns

## Available Tools

| Tool | Description |
|------|-------------|
| `semantic_search` | Search codebase by meaning — finds code by what it does, not exact symbol names |
| `view_signatures` | Extract function signatures, class definitions, and declarations from files |
| `graphrag` | Query the live graph of files and symbols; no index, embeddings, or LLM required |
| `structural_search` | Search or rewrite code by AST structure using ast-grep pattern syntax |

---

## Octomind

[Octomind](https://github.com/Muvon/octomind) is a companion AI agent runtime. Its `developer:general` agent includes Octocode search and graph tools alongside OctoFS file tools.

```bash
# Install Octomind
curl -fsSL https://raw.githubusercontent.com/muvon/octomind/master/install.sh | bash

# Start the developer agent in your project
cd /path/to/your/project
octomind run developer:general
```

The first run may install required tools and ask for model credentials. See the [Octomind quick start](https://github.com/Muvon/octomind#quick-start) for installation and model access.

---

## Claude Code (CLI)

Claude Code is Anthropic's command-line AI assistant. It supports MCP via the `/mcp` command.

### Command-Line Setup (Recommended)

```bash
# Add Octocode to Claude Code
claude mcp add octocode -- octocode mcp --path /path/to/your/project

# Verify connection
claude
> /mcp
# You should see octocode in the list
```

### Manual Config Setup

If you prefer editing the config file directly:

**Config location:** `~/.claude.json`

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

### Usage

```bash
claude
> /mcp
# Lists available MCP servers

> Search my codebase for authentication logic
# Claude uses semantic_search automatically

> What files depend on src/payment/mod.rs?
# Claude uses graphrag to query dependencies
```

---

## Claude Desktop

Claude Desktop is Anthropic's GUI application for macOS and Windows.

### Setup

**macOS config:** `~/Library/Application Support/Claude/claude_desktop_config.json`

**Windows config:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

### Multiple Projects

```json
{
  "mcpServers": {
    "octocode-rust": {
      "command": "octocode",
      "args": ["mcp", "--path", "/projects/rust-app"]
    },
    "octocode-python": {
      "command": "octocode",
      "args": ["mcp", "--path", "/projects/python-api"]
    }
  }
}
```

### Verify Connection

1. Restart Claude Desktop after editing config
2. Click **Add files, connectors, and more** at the bottom left of the message box
3. Open **Connectors** to see Octocode and its tools

---

## Cursor

Cursor is an AI-powered code editor (VS Code fork) with native MCP support.

### Setup

**Method 1: Settings UI (Easiest)**

1. Open Cursor's settings
2. Go to the MCP page (its name and place differ between versions)
3. Add a custom server
4. Paste the config:

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

**Method 2: Config File**

**Config location:** `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project)

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

### Usage

Restart Cursor after adding the config. The Octocode tools will be available in the AI chat.

---

## Windsurf

Windsurf is an AI-powered IDE with MCP support. It is now called Devin Desktop.

### Setup

Add Octocode to your user configuration, `~/.config/devin/mcp_config.json`:

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

### Project-Specific Config

Create `.devin/mcp_config.json` in your project root:

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "."]
    }
  }
}
```

---

## VS Code (with Cline or Continue)

VS Code supports MCP through extensions like Cline and Continue.dev.

### Cline Extension

1. Install [Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) from VS Code marketplace
2. Open Cline sidebar
3. Click the MCP icon in the header
4. Add server configuration:

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

### Continue.dev Extension

1. Install [Continue](https://continue.dev/) extension
2. Create the folder `.continue/mcpServers` in your project root
3. Save this as `.continue/mcpServers/mcp.json`:

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

---

## Zed Editor

Zed is a high-performance editor with built-in MCP support.

### Setup

**Config location:** `~/.config/zed/settings.json`

```json
{
  "context_servers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

---

<details>
<summary><strong>📦 More MCP Clients</strong></summary>

### Replit

Replit's [documentation](https://docs.replit.com/build/connect-via-mcp.md) describes custom MCP servers by HTTPS URL only, not as a local command, so there is no setup for Octocode here.

### Amazon Q

Amazon Q Developer supports MCP in IDE extensions. AWS ends support for these extensions on April 30, 2027.

Add the configuration to `~/.aws/amazonq/default.json`, or to `.amazonq/default.json` in your project:

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    }
  }
}
```

### Sourcegraph Cody

Cody can use local MCP servers after an Enterprise admin turns on the `agentic-context-mcp-enabled` feature flag.

1. Open your editor's Cody settings
2. Add Octocode under `cody.mcpServers`, with the same `command` and `args` as above

### Goose

Goose is a CLI AI assistant with MCP support.

```bash
# Add Octocode to Goose: choose "Add Extension", then "Command-line Extension",
# and enter this command: octocode mcp --path /path/to/your/project
goose configure

# Or use it for one session only
goose session --with-extension "octocode mcp --path /path/to/your/project"
```

### Gemini Code Assist

Google's Gemini Code Assist supports MCP.

- **VS Code**: add Octocode under `mcpServers` in `~/.gemini/settings.json`, with the same `command` and `args` as above
- **IntelliJ**: create `mcp.json` in the IDE's configuration directory with the same content

### Gemini CLI

Google's Gemini CLI supports MCP.

```bash
# Add Octocode
gemini mcp add octocode octocode mcp -- --path /path/to/your/project
```

### Open WebUI

Open WebUI is an open-source web interface for LLMs. It cannot start a local command itself, so run Octocode behind [mcpo](https://github.com/open-webui/mcpo), a proxy that turns an MCP server into an OpenAPI server:

```bash
uvx mcpo --port 8000 -- octocode mcp --path /path/to/your/project
```

Then add `http://localhost:8000` in Open WebUI as an **OpenAPI** connection, not an MCP one.

### Jan AI

Jan is a local AI assistant with MCP support.

1. Open Jan settings
2. Navigate to **MCP Servers**
3. Add server configuration

### Raycast

Raycast is a productivity launcher with AI features and MCP support.

1. Run the **Install MCP Server** command in Raycast
2. Enter `octocode` as the command and `mcp --path /path/to/your/project` as its arguments

</details>

---

## HTTP Mode (Custom Integrations)

For web-based integrations or testing, Octocode can run as an HTTP server:

```bash
# Start HTTP server
octocode mcp --bind 0.0.0.0:12345 --path /path/to/your/project

# Now accessible at http://localhost:12345
```

### HTTP API

Send JSON-RPC requests to the HTTP endpoint. First open a session, then send its ID with every request. The replies arrive as server-sent events, with the JSON in the `data:` lines:

```bash
# Open a session and keep its ID
SESSION=$(curl -s -D - -o /dev/null http://localhost:12345 \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 0,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-06-18",
      "capabilities": {},
      "clientInfo": {"name": "curl", "version": "<version>"}
    }
  }' | tr -d '\r' | awk 'tolower($1) == "mcp-session-id:" {print $2}')

curl http://localhost:12345 \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Session-Id: $SESSION" \
  -d '{"jsonrpc": "2.0", "method": "notifications/initialized"}'

# Call a tool
curl http://localhost:12345 \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Session-Id: $SESSION" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "semantic_search",
      "arguments": {
        "query": "authentication",
        "mode": "code",
        "max_results": 5
      }
    }
  }'
```

---

## Troubleshooting

### MCP Server Not Appearing

**Symptom:** The Octocode server doesn't show up in your MCP client.

**Solutions:**
1. Verify Octocode is installed: `octocode --version`
2. Check the path in your config is absolute (not relative)
3. Restart your MCP client after config changes
4. Check logs for errors: run `octocode logs` in the project directory

### Tools Not Working

**Symptom:** MCP server appears but tools return errors.

**Solutions:**
1. If `semantic_search` finds nothing, index your project: `cd /your/project && octocode index`. The other tools need no index
2. If you use a cloud embedding provider, check that its API key is set: `echo $VOYAGE_API_KEY`
3. Verify the project path in MCP config matches your indexed project

### Permission Errors

**Symptom:** "Permission denied" or "Command not found" errors.

**Solutions:**
1. Ensure `octocode` is in your PATH: `which octocode`
2. Use absolute path in config: `"command": "/usr/local/bin/octocode"`
3. Check file permissions: `ls -la $(which octocode)`

### Multiple Projects

**Symptom:** Want to use Octocode with multiple projects.

**Solution:** Add multiple server entries with different names:

```json
{
  "mcpServers": {
    "octocode-work": {
      "command": "octocode",
      "args": ["mcp", "--path", "/home/user/work-project"]
    },
    "octocode-personal": {
      "command": "octocode",
      "args": ["mcp", "--path", "/home/user/personal-project"]
    }
  }
}
```

### Debug Mode

Enable debug logging to troubleshoot issues:

```bash
octocode mcp --path /your/project --debug
```

This writes debug-level logs to a file. In the project directory, read them with `octocode logs`, or follow them live with `octocode logs --follow`.

---

## Environment Variables

Octocode respects these environment variables:

```bash
# Optional: embedding provider API key. The defaults are local FastEmbed models (no key needed)
export VOYAGE_API_KEY="your-key"        # Voyage (cloud)
export JINA_API_KEY="your-key"          # Jina (cloud)
export OPENAI_API_KEY="your-key"        # OpenAI
export GOOGLE_API_KEY="your-key"        # Google

# Optional: LLM provider for AI commands and LLM re-ranking of search results
export OPENROUTER_API_KEY="your-key"    # Multi-provider LLM
export ANTHROPIC_API_KEY="your-key"     # Claude models
export DEEPSEEK_API_KEY="your-key"      # DeepSeek models
```

Set these in your shell profile (`~/.bashrc`, `~/.zshrc`) or MCP client config:

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/project"],
      "env": {
        "VOYAGE_API_KEY": "your-key"
      }
    }
  }
}
```

---

## Next Steps

- **[Commands Reference](COMMANDS.md)** — Learn all Octocode CLI commands
- **[Configuration](CONFIGURATION.md)** — Customize indexing and search behavior
- **[Architecture](ARCHITECTURE.md)** — Understand how Octocode works under the hood
