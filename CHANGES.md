# 1.2.0 (27.05.2026)

## Fixes
- Plugin tool errors (WASM rc != 0 with message) now surface to MCP clients as `ToolsCallResult{isError:true, content:[{text:<plugin message>}]}`. Previously every plugin-level error collapsed to a generic JSON-RPC `-32603 internal server error`, hiding cases like "entry not found: 118" and making `notes_plugin.update_entry` / `delete_entry` look broken when the real cause was an invalid id.
- `EventMCPToolCalled.IsError` now also reflects `result.IsError`, so observability still flags plugin-level errors after the surfacing change.

## Security
- Plugin tool error messages are sanitized via `isSafeErrorMessage` before being forwarded to MCP clients: messages containing filesystem paths (`/`, `\`), token markers, or `.db` / `.wasm` substrings are replaced with a generic `"tool error"` string. The original is logged server-side via slog for operators.

## Features
- `loader.allow_unsigned_plugins: true` in `config.yaml` now actually relaxes plugin trust checks (missing-from-registry + signature mismatch) at load time. The field was previously parsed but never wired to the loader, so unsigned/dev plugins failed to load regardless. Local development only — leave `false` in production.

# 1.1.0 (17.04.2026)

## Features
- `/admin/agents` page shows an "MCP endpoint" card with the absolute server URL, Bearer auth header, copy-pasteable Claude Code / Claude Desktop config, and a curl sanity check.
- Sidebar nav reorganized: `Plugins` and `Agents` moved from the Workspace section into Administration, where every other `/admin/*` link already lives.

## Fixes
- Apply WAL + 5s `busy_timeout` to all system SQLite databases (`audit.db`, `settings.db`, `plugins.db`, `host_grants.db`, tokens, users). Previously concurrent writers hit `SQLITE_BUSY` and audit entries were silently dropped under load.
- Vendored frontend assets (htmx, mermaid) ship in the Docker image; the over-broad `vendor/` `.gitignore` rule was excluding them from the build context.

## Security
- `SetPermissions` now invalidates the agent token cache. Previously a narrowed agent kept its old wildcard permissions on `/mcp` for up to 30s after the admin restricted them.
- Pin exact npm devDependency versions (`@playwright/test`, `typescript`) instead of `^` ranges so a compromised upstream release cannot be pulled in automatically.

# 1.0.3 (17.04.2026)
## Fixes
- Bundle IANA tzdata into the binary so cron timezones (e.g. `Europe/Berlin`) work on Windows and minimal container images.

# 1.0.2 (17.04.2026)

## Fixes
- Default UI language is now always English

# 1.0.1 (16.04.2026)

## Fixes
- Release workflow now opens the post-release PR against `plekt-dev/registry`

# 1.0.0 (16.04.2026)

## Initial release
