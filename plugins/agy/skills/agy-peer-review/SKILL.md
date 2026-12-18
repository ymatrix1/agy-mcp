---
name: agy-peer-review
description: Get an independent second opinion from agy (Gemini) on a diff, branch, plan, design or piece of code. Use when the user asks for a peer review, a second opinion, "have agy review this", or a cross-check of your own work.
---

# Peer review with agy

Use the `agy` MCP tools (`agy_run`, `agy_run_sync`, `agy_wait`, `agy_status`, `agy_usage`).

## Procedure

1. **Check quota first when the review is optional.** Pass `priority: "optional"`; the server refuses the run if the model's quota is low. A refusal is not an error: report that the review was skipped and why.
2. **Build a self-contained prompt.** State the goal, what to look at (branch vs base, file paths) and the review criteria. Always include: "Do not modify any files. Write your findings directly in your final answer; do not delegate to a subagent and do not start background commands. Run any verification in the foreground."
3. **Choose the shape.**
   - Short review: `agy_run_sync` with `cwd` set to the repo root.
   - Long review: `agy_run` and continue other work. The plugin hook wakes you when it finishes; otherwise call `agy_wait`.
   - Untrusted repo or one whose `AGENTS.md`/hooks must not influence the run: `isolated: true`, and name files by absolute path in the prompt (do not combine with `cwd`/`dirs`).
4. **Collect.** On `done`, read `result`. On `failed`/`cancelled`, still read `result` and check `partial`; see the agy-recover skill.
5. **Verify before relaying.** Treat findings as leads, not facts. Check each against the code, and tell the user which you confirmed, which you dismissed and why.
6. **Follow up** with the returned `conversation_id` instead of restating context. Two runs on one conversation cannot overlap.

## Don't

- Don't trust "I did not modify files" blindly; run `git status` after a review.
- Don't pass a leading `/command` expecting expansion; prompts are literal.
