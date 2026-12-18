---
name: agy-recover
description: Diagnose and recover a failed, cancelled, partial or stuck agy job. Use when agy_status/agy_wait/agy_run_sync returns state failed or cancelled, a failure_reason, partial=true, or a job that seems stuck.
---

# Recovering agy jobs

Always read `result` even on `failed`/`cancelled`; `partial: true` means it is not a verified final answer.

| `failure_reason` | Action |
|---|---|
| `quota_exhausted` | Call `agy_usage` for reset times; wait, then retry (reuse `conversation_id` if present). Don't loop. |
| `timeout` | Raise `timeout`, narrow the task, or continue the conversation (`recovery` explains). |
| `spawn_failed` | agy not startable. Use the agy-setup skill (`agy-mcp doctor`). |
| `agy_error` | Read `error` and `retryable`. If it says not signed in, ask the user to run `agy login`. If tool actions were denied, adjust the prompt. |
| `background_aborted` | The run waited on a background shell command. Re-run with verification in the foreground; do not continue the conversation. |
| `interrupted` | The job process vanished. Check `agy_status` again, then re-run. |
| `unknown` or unrecognized | Treat as `unknown`; show the user `error`. |

Other cases:
- **Still running after a wait:** the `job_id` stays valid; call `agy_wait` again. `progress_updated_at` and `step_index` show whether it is advancing.
- **Conflict error continuing a thread:** another run holds that `conversation_id`; wait for it.
- **Answer is only narration** ("waiting for the subagent"): continue the same `conversation_id` asking the agent to write its findings directly.
- **Retry safely** by reusing the same `idempotency_key` with the same request.
