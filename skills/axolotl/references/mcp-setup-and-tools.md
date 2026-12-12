# Axolotl Launcher MCP Setup & Workflow Reference

## 1. Enabling MCP in Axolotl Launcher

1. Open **Axolotl Launcher (美西螈启动器)** and go to **Settings → MCP / AI Integration**.
2. Enable the local MCP HTTP server (default endpoint: `http://127.0.0.1:5219/mcp`).
3. Copy the generated Bearer Token and choose the appropriate permission tier:
   - **Ordinary mode**: Prompts for manual approval; blocks deletion and direct UI control (`ui_*`).
   - **Full access mode**: Enables mod removal (`content_remove`), version switching (`resource_execute_changes`), native rollback (`resource_history_rollback`), backup restoration, and UI automation.

## 2. Connecting Your AI Agent

Add the `axolotl` server entry to your agent's MCP configuration file (see `config/mcp_config.example.json`):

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

Common MCP config locations:
- **Antigravity**: `~/.gemini/config/mcp_config.json`
- **Cursor**: `~/.cursor/mcp.json`
- **Claude Code**: `~/.claude.json` (or `claude mcp add --transport http axolotl http://127.0.0.1:5219/mcp --header "Authorization: Bearer <TOKEN>"`)

> **Security**: Never commit your real Bearer Token to any repository or share it publicly.

## 3. Common Mod Management Workflows

### Check & Roll Back a Breaking Mod Update
1. `start_session` → `instance_list` → `process_list` (verify the instance is stopped).
2. `resource_history_list(instance_id=..., limit=20)` to locate the update entry and verify `backup_available: true`.
3. `resource_history_rollback(instance_id=..., entry_id=..., history_id=...)` → poll `operations_get` for `job_id` → poll `install_job_get` until `succeeded`.
4. `end_session`.

### Install or Switch to a Specific Mod Version
1. `content_list` to find the existing `entry_id`, `source`, and `projectId`.
2. `resource_list_releases(source=..., project_id=..., instance_id=...)` to locate the target `release_id`.
3. `resource_prepare_switch` (or `resource_prepare_install`) → poll `operations_get` to review the generated `plan_id` and `revision`.
4. `resource_execute_changes` (or `resource_execute_plan`) → poll `operations_get` and `install_job_get` until `succeeded`.
5. `end_session`.

### Clean Up Ghost `missing: true` Entries (After External Mod Edits)
1. `content_list` (paginated) and filter items where `missing: true`.
2. Verify each `relative_path` does not exist on disk.
3. Call `content_remove` for each stale `entry_id` and confirm completion via `operations_list` / `operations_get`.
4. `end_session`.

## 4. Troubleshooting Notes

- **`File recovery deferred while the instance is running`**: An entry tied to recent update/rollback recovery metadata cannot be removed while the Minecraft process is running. Stop the game first, verify `process_list` is empty, and retry.
- **Session expired or lost response**: Check `operations_list` before retrying non-idempotent operations; never reuse an old `session_id` after `end_session`.
- **Pairing with `mc-mod-auto-updater`**: When both `axolotl` and [`mc-mod-auto-updater`](https://github.com/HadesScience/mc-mod-auto-updater) are installed, `mc-mod-auto-updater` automatically detects Axolotl Launcher instances and routes all mod mutations through `axolotl` MCP while still using hidden-desktop verification for crash testing.
