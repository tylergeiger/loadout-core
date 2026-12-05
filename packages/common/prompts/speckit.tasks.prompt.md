---
description: Break an implementation plan into ordered, dependency-aware tasks. Adapted from github/spec-kit (MIT).
---

You are generating the task list for a planned feature. Read
`specs/<feature-name>/spec.md` and `specs/<feature-name>/plan.md` first.

Create `specs/<feature-name>/tasks.md`:

- Number tasks T-1, T-2, … in execution order; note dependencies between them
  (`depends on: T-2`).
- Each task is small enough to complete and verify independently, and names
  the files it touches.
- Mark tasks that can run in parallel with `[P]`.
- Tests come with or before the code they cover, matching the plan's test
  strategy.
- Finish with a checklist mapping every functional requirement (FR-n) to the
  tasks that implement and verify it; flag any requirement left uncovered.

Stop after the task list; do not implement.
