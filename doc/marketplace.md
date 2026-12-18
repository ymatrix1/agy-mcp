# Claude Code marketplace and plugin

This fork adds a Claude Code plugin marketplace on top of agy-mcp. The Go server is unchanged.

## Install

```text
/plugin marketplace add ymatrix1/agy-mcp
/plugin install agy@agy-mcp
```

You still need `agy-mcp` and `agy` (1.1.15+, signed in) on `PATH`; see [setup](setup.md). Run `/agy:doctor` to check.

## What the `agy` plugin provides

| Piece | Purpose |
|---|---|
| MCP server `agy` | Runs `agy-mcp` (tools appear as `mcp__plugin_agy_agy__*`). |
| Hook | `asyncRewake` PostToolUse hook that wakes Claude when an `agy_run` job ends, see [completion wake](claude-code.md). |
| Skill `agy-setup` | Install, verify and troubleshoot. |
| Skill `agy-peer-review` | Second opinions on diffs, plans and code. |
| Skill `agy-delegate` | Background tasks with `json_schema`, idempotency and continuation. |
| Skill `agy-recover` | Failure reasons, partial results, quota. |
| Skill `agy-media` | Understand, generate and edit images by file path; audio/video untested. |
| Commands | `/agy:review`, `/agy:doctor`, `/agy:image`. |

## Notes

- If you registered the server manually (`claude mcp add agy`), remove it or the plugin to avoid duplicate tools. The plugin's hook matches only the plugin's server name.
- Media goes through the text prompt as absolute paths; the tools have no attachment parameter. Adding first-class media parameters would be a Go change and is not done here.
- Validate the manifests with `claude plugin validate .` from the repo root.
