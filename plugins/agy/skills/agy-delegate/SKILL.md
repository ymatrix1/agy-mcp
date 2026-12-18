---
name: agy-delegate
description: Hand a self-contained task (research, analysis, a bounded code change) to agy as a background job and collect the result later. Use when the user says to delegate to agy/Gemini, or wants a long task run in parallel while you keep working.
---

# Delegate a task to agy

1. **Scope it.** The task must be self-contained: agy has none of this conversation. Put goal, constraints, relevant absolute paths and the expected output format in the prompt. For machine-readable output pass `json_schema` (inline, or an absolute path).
2. **Say whether it may edit.** Runs can write anywhere under `cwd` and `dirs`. If edits are not wanted, say so in the prompt. Concurrent fresh runs in one directory share a working tree: do not start two editing runs on the same files.
3. **Start it.** `agy_run` with `cwd`, optional `model` (an id from `list_models`, not a display label), `effort` (low|medium|high|xhigh; omit unless needed), a `timeout` (Go duration, max 24h) and an `idempotency_key` if a transport retry is possible.
4. **Don't poll.** The plugin's hook wakes you with the `job_id` when the job ends. Meanwhile do other work. If you must block, `agy_wait` (bounded, default 90s; call again to keep waiting).
5. **Collect** with `agy_status`/`agy_wait`, read `result`, check `partial`, and review any file changes (`git diff`) before presenting them.
6. **Stop** a job with `agy_cancel`; it settles to `cancelled` shortly after.
7. **Continue** with `conversation_id` (or `continue_latest`, not both). `list_sessions` finds older threads.

Prompt tips: tell the agent to run builds and tests in the foreground and not to spawn subagents for the real work; both lose output in headless mode.
