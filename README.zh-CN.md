<h1 align="center">Axolotl Launcher Skill &amp; MCP（美西螈启动器技能）</h1>

<p align="center">
  <a href="./README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Agent%20Skill-Compatible-blue" alt="Agent Skill Compatible" />
  <img src="https://img.shields.io/badge/MCP-Streamable%20HTTP-purple" alt="MCP Streamable HTTP" />
  <img src="https://img.shields.io/badge/Launcher-Axolotl%20Launcher-2ea44f" alt="Axolotl Launcher" />
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License" />
</p>

专为 **美西螈启动器（Axolotl Launcher）** 打造的 **AI Agent Skill 与 MCP 接入套件**。支持 Antigravity、Claude Code、Cursor、OpenAI Codex、Gemini CLI 等智能体，通过美西螈启动器内置的本地 MCP 服务（`http://127.0.0.1:5219/mcp`）安全、规范地管理 Minecraft 实例、模组、更新回滚、存档备份、日志排障、种子分析与启动配置。

---

## 核心能力

- **规范的会话与权限控制**：严格遵循美西螈启动器 `start_session` → 轮询 `operations_get` / `install_job_get` → `end_session` 生命周期，完整兼容普通授权模式与完全访问模式（Full Access）。
- **原生模组与整合包管理**：通过启动器原生计划/执行接口完成模组安装、更新、版本切换、启停用、清理 `missing` 幽灵记录以及**一键历史备份回滚（`resource_history_rollback`）**，确保磁盘文件、启动器数据库与本地 `.old` 备份 100% 同步。
- **全功能覆盖**：支持实例与分组管理、Java 与内存参数设置、日志检索、世界存档与快照备份恢复、独立服务端管理、投影文件编辑、种子群系/结构/矿物分析、联机、皮肤与截图管理。
- **与 [`mc-mod-auto-updater`](https://github.com/HadesScience/mc-mod-auto-updater) 无缝联动**：同时安装两个技能时，`mc-mod-auto-updater` 会自动识别美西螈启动器实例，优先调用本技能和 `axolotl` MCP 执行模组变更与回滚，并配合 Windows 隐藏桌面静音测试完成崩溃验证。

---

## 安装与配置

### 第一步：安装 Agent Skill

#### 方式一：复制提示词让 AI Agent 自动安装（推荐，零命令行）

```text
请帮我从 https://github.com/HadesScience/axolotl-launcher-skill 安装「axolotl」Agent Skill 到你对应的全局技能目录中：
1. 如果本机可用 `npx`，可直接执行 `npx skills add HadesScience/axolotl-launcher-skill -g`；否则请将仓库克隆或下载到临时目录，把其中的 `skills/axolotl/` 完整复制到你的全局技能目录（例如 `~/.gemini/config/skills/axolotl/`、`~/.claude/skills/axolotl/`、`~/.cursor/skills/axolotl/`、`~/.codex/skills/axolotl/` 或 `~/.config/opencode/skills/axolotl/`）。
2. 安装完成后清理临时下载/克隆文件。
3. 校验 `SKILL.md` 与 `references/mcp-setup-and-tools.md` 均已就位，并引导我对照 `config/mcp_config.example.json` 配置本地 `axolotl` MCP 服务（`http://127.0.0.1:5219/mcp`）及我的 Bearer Token。
```

#### 方式二：使用 `npx skills` 一键安装

```bash
npx skills add HadesScience/axolotl-launcher-skill -g
```

#### 方式三：手动安装

将 `skills/axolotl/` 复制到对应 AI Agent 的全局技能目录：

| AI Agent | 全局技能目录 |
| :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/axolotl/` |
| **Claude Code** | `~/.claude/skills/axolotl/` |
| **Cursor** | `~/.cursor/skills/axolotl/` |
| **OpenAI Codex** | `~/.codex/skills/axolotl/` |
| **OpenCode** | `~/.config/opencode/skills/axolotl/` |

### 第二步：接入本地 `axolotl` MCP 服务

1. 打开**美西螈启动器（Axolotl Launcher）**，进入 **设置 → MCP / AI 集成**，开启本地 MCP HTTP 服务（默认地址 `http://127.0.0.1:5219/mcp`），复制生成的 **Bearer Token**。
2. 参考 [`config/mcp_config.example.json`](./config/mcp_config.example.json)，将如下配置合并到你的 AI Agent MCP 配置文件中（Antigravity 默认路径为 `~/.gemini/config/mcp_config.json`），把 `<YOUR_AXOLOTL_MCP_TOKEN>` 替换为你自己的令牌：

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

> **安全提示**：切勿将你本机真实的 Bearer Token 提交到 Git 仓库或分享给他人。

---

## 使用示例

在 AI Agent 中输入 `/axolotl`（Codex 中为 `$axolotl`）或直接用自然语言描述需求：

- *“/axolotl 帮我把刚才更新报错的 3 个钠系模组一键回退回之前的版本。”*
- *“/axolotl 检查启动器里有没有 `missing` 的旧版幽灵模组记录并清理干净。”*
- *“/axolotl 查一下当前实例的 Java 和内存配置，并给主存档创建一个快照备份。”*
- *“/axolotl 看看最近的下载和安装队列里有没有失败的任务。”*

---

## 仓库结构

```text
axolotl-launcher-skill/
├── README.md                                  # 英文文档
├── README.zh-CN.md                            # 简体中文文档
├── LICENSE                                    # MIT 开源协议
├── config/
│   └── mcp_config.example.json                # 脱敏版 MCP 服务配置模板
└── skills/
    └── axolotl/
        ├── SKILL.md                           # Agent Skill 主指令与安全规范
        └── references/
            └── mcp-setup-and-tools.md         # MCP 接入步骤、常用工作流与排障参考
```

---

## 开源协议

[MIT](./LICENSE) © 2026 HadesScience
