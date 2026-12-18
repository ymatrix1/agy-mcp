---
name: agy-setup
description: Install, verify and troubleshoot agy-mcp and the Antigravity CLI (agy). Use when an agy_* tool is missing or fails to start, when the user says "set up agy", or before first use of the agy plugin.
---

# agy setup

The plugin registers an MCP server named `agy` that runs the `agy-mcp` binary. Two things must be on `PATH`: `agy-mcp` and `agy` (1.1.15 or newer, signed in).

## Steps

1. Check both binaries: `agy-mcp doctor` (it checks agy, its version, the state directory and sign-in). If `agy-mcp` is not found, install it:
   - macOS/Linux: `brew install tphakala/tap/agy-mcp`
   - Any OS with Go 1.27+: `go install github.com/tphakala/agy-mcp/v2@latest`
   - Or a release archive from https://github.com/tphakala/agy-mcp/releases
2. If agy is missing or not signed in, ask the user to run `agy login` themselves. Sign-in is interactive and must not be done on their behalf.
3. Restart Claude Code (or run `/mcp`) so the `agy` server connects, then call `list_models` to confirm the tools respond.
4. If runs hang at startup, agy is launching slow MCP servers from its own `mcp_config.json`; suggest a per-server `timeout` there.

## Things to tell the user

- Runs use `--dangerously-skip-permissions`: the agent can edit files under `cwd` and `dirs`.
- A custom `AGY_MCP_STATE_DIR` must also be exported in the shell, or the completion-wake hook looks in the wrong place and never fires.
- If the server was also added manually with `claude mcp add agy`, remove one of the two to avoid duplicate tools; the hook in this plugin matches only the plugin's own server (`mcp__plugin_agy_agy__*`).
