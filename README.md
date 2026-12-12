<h1 align="center">Axolotl Launcher Skill &amp; MCP</h1>

<p align="center">
  <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Agent%20Skill-Compatible-blue" alt="Agent Skill Compatible" />
  <img src="https://img.shields.io/badge/MCP-Streamable%20HTTP-purple" alt="MCP Streamable HTTP" />
  <img src="https://img.shields.io/badge/Launcher-Axolotl%20Launcher-2ea44f" alt="Axolotl Launcher" />
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License" />
</p>

An **AI Agent Skill & MCP integration kit** for **Axolotl Launcher (美西螈启动器)**. It enables Antigravity, Claude Code, Cursor, OpenAI Codex, Gemini CLI, and other Agent Skills / MCP-compatible AI agents to safely inspect, configure, mod, roll back, back up, launch, and debug Minecraft instances through Axolotl Launcher's built-in local MCP server (`http://127.0.0.1:5219/mcp`).

---

## Key Capabilities

- **Safe Session Lifecycle**: Enforces Axolotl Launcher's `start_session` → `operations_get` / `install_job_get` → `end_session` protocol so launcher control indicators, deferred jobs, and permissions are always handled cleanly.
- **Native Mod & Modpack Management**: Install, update, switch versions, toggle enable/disable, remove stale `missing` entries, and execute native **one-click history rollbacks** (`resource_history_rollback`) while keeping Axolotl Launcher's database and local `.old` rollback backups 100% in sync.
- **Full Instance & World Control**: Manage instances, Java runtimes, memory/launch flags, worlds, backups/restores, logs, managed dedicated servers, schematics, seed analysis, multiplayer, skins, and screenshots.
- **Seamless Pairing with [`mc-mod-auto-updater`](https://github.com/HadesScience/mc-mod-auto-updater)**: When both skills are installed, `mc-mod-auto-updater` automatically detects Axolotl Launcher instances and routes all mod updates/rollbacks through `axolotl` MCP while still performing silent Windows hidden-desktop crash verification.

---

## Installation

### Step 1: Install the Agent Skill

#### Option A: Ask Your AI Agent to Install (Copy & Paste Prompt, Recommended)

```text
Please install the "axolotl" Agent Skill from https://github.com/HadesScience/axolotl-launcher-skill into your global skills directory:
1. If `npx` is available, run `npx skills add HadesScience/axolotl-launcher-skill -g`; otherwise clone or download the repository to a temporary folder and copy `skills/axolotl/` into your global skills directory (e.g., `~/.gemini/config/skills/axolotl/`, `~/.claude/skills/axolotl/`, `~/.cursor/skills/axolotl/`, `~/.codex/skills/axolotl/`, or `~/.config/opencode/skills/axolotl/`).
2. Remove any temporary download/clone files when done.
3. Verify that `SKILL.md` and `references/mcp-setup-and-tools.md` are installed cleanly, and guide me to configure the local `axolotl` MCP server (`http://127.0.0.1:5219/mcp`) with my Bearer token from Axolotl Launcher settings.
```

#### Option B: Via `npx skills`

```bash
npx skills add HadesScience/axolotl-launcher-skill -g
```

#### Option C: Manual Installation

Copy `skills/axolotl/` into your AI Agent's global skills directory:

| AI Agent | Global Skills Directory |
| :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/axolotl/` |
| **Claude Code** | `~/.claude/skills/axolotl/` |
| **Cursor** | `~/.cursor/skills/axolotl/` |
| **OpenAI Codex** | `~/.codex/skills/axolotl/` |
| **OpenCode** | `~/.config/opencode/skills/axolotl/` |

### Step 2: Configure the Local `axolotl` MCP Server

1. Open **Axolotl Launcher**, go to **Settings → MCP / AI Integration**, enable the local MCP server (`http://127.0.0.1:5219/mcp`), and copy your **Bearer Token**.
2. Merge [`config/mcp_config.example.json`](./config/mcp_config.example.json) into your agent's MCP config (e.g., `~/.gemini/config/mcp_config.json` for Antigravity) and replace `<YOUR_AXOLOTL_MCP_TOKEN>` with your own token:

```json
{
  "mcpServers": {
    "axolotl": {
      "url": "http://127.0.0.1:5219/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_AXOLOTL_MCP_TOKEN>"
      }
    }
  }
}
```

> **Security**: Never commit your real Bearer Token to Git or share it publicly.

---

## Usage Examples

Invoke `/axolotl` (or `$axolotl` in Codex) or describe what you want in natural language:

- *"/axolotl Check what mods were updated today and roll back the Sodium mods to their previous versions."*
- *"/axolotl Clean up all `missing` ghost mod entries in this instance."*
- *"/axolotl List my Minecraft instances, check Java/memory settings, and back up my main world."*
- *"/axolotl Search the latest logs for errors and check if any install jobs failed."*

---

## Repository Structure

```text
axolotl-launcher-skill/
├── README.md                                  # English documentation
├── README.zh-CN.md                            # Chinese documentation (简体中文)
├── LICENSE                                    # MIT License
├── config/
│   └── mcp_config.example.json                # Sanitized MCP server config template
└── skills/
    └── axolotl/
        ├── SKILL.md                           # Main Agent Skill instructions & safety rules
        └── references/
            └── mcp-setup-and-tools.md         # MCP setup guide, workflows & troubleshooting
```

---

## License

[MIT](./LICENSE) © 2026 HadesScience
