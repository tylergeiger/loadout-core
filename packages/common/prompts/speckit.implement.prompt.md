---
description: Execute the task list for a feature, in order, verifying as you go. Adapted from github/spec-kit (MIT).
---

You are implementing a feature from `specs/<feature-name>/tasks.md`. Read the
spec, plan, and task list before writing any code.

- Execute tasks in order, respecting `depends on:` notes; parallel-marked
  `[P]` tasks may be batched.
- After each task, run the relevant tests or checks before moving on; a
  failing check stops progress on dependent tasks until fixed.
- Keep changes scoped to what the task names — if the plan turns out to be
  wrong, stop and report the mismatch rather than improvising around it.
- Track progress by checking tasks off in `tasks.md` as they complete.
- Finish with a summary: tasks completed, checks run, and any functional
  requirement from the spec that remains unverified.
