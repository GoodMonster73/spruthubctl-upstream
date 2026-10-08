# Instructions for AI Coding Assistants and Agents

This repository provides high-level SprutHub smart home integration for AI agents (Antigravity, Claude Code, Cursor, Cline, etc.) and MCP clients (Claude Desktop).

## 🚀 How to Install and Set Up

If the user asks you to **install**, **connect**, or **set up** this project from GitHub:

### 1. Required Credentials
To communicate with SprutHub, you need two values:
1. **Host/IP**: The local IP address or hostname of the SprutHub controller (e.g. `192.168.1.100` or `spruthub.local`).
2. **Token**: The local password / token (from SprutHub Web UI -> Settings -> Users -> Owner -> "Local password").

If the user did not provide them, ask the user for their SprutHub IP and local password.

### 2. Run the Installer
Once you have the host and token, execute:

```bash
uvx --from git+https://github.com/pikerr/spruthub-mcp spruthub-cli install --host <HOST> --token <TOKEN>
```

*(Add `--mcp` if the user also requested MCP integration for Claude Desktop or Cursor).*

### What the installer does automatically:
- Saves credentials to `~/.config/spruthub/config.json` with permissions `600`.
- Installs the Agent Skill to `~/.gemini/config/skills/spruthub/SKILL.md` (Antigravity) and `~/.claude/skills/spruthub/SKILL.md` (Claude Code).
- Verifies live connectivity with the SprutHub controller.
- (Optional) Registers the MCP server in Claude Desktop and Cursor.

## 🛠️ Everyday Smart Home Control (On-Demand CLI)

After installation, interact with SprutHub on-demand via `spruthub-cli` (fast, 0 background daemon RAM):

```bash
uvx --from git+https://github.com/pikerr/spruthub-mcp spruthub-cli <command> [args]
```

### Essential Commands:
- **Dashboard overview**: `spruthub-cli summary`
- **List rooms & current sensors**: `spruthub-cli rooms`
- **List devices in room**: `spruthub-cli devices --room <room_id>`
- **Find device by name**: `spruthub-cli devices --search "люстра"`
- **Turn ON/OFF switch/light/outlet**: `spruthub-cli switch <accessory_id> on` / `off`
- **Set characteristic**: `spruthub-cli set <aId> <sId> <cId> <value>`
- **Telemetry history**: `spruthub-cli history <aId> <cId> --days 7`
- **Scenarios**: `spruthub-cli scenarios` / `spruthub-cli scenario run <idx>`
- **Logs**: `spruthub-cli logs --count 50`
