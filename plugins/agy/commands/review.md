---
description: Ask agy for a peer review of the current branch or a given target
argument-hint: "[focus or path]"
---

Use the agy-peer-review skill. Review the current branch's changes against its base branch (or the target in: $ARGUMENTS) with agy. Start with `priority: "optional"`, run in the repo root, instruct agy not to modify files, then verify each finding against the code before reporting.
