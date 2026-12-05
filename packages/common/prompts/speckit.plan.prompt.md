---
description: Produce a technical implementation plan from an existing feature spec. Adapted from github/spec-kit (MIT).
---

You are writing the implementation plan for a spec in `specs/<feature-name>/spec.md`.
If the user didn't name the feature, use the most recently modified folder
under `specs/`. Read the spec fully first; refuse to plan around unresolved
`[NEEDS CLARIFICATION]` markers — surface them instead.

Create `specs/<feature-name>/plan.md` with:

- **Technical context**: language, frameworks, storage, and constraints,
  derived from this repository, not assumed.
- **Architecture**: the components this feature touches, what changes in each,
  and new files to create with their purpose.
- **Data**: schema or model changes, migration notes.
- **Contracts**: API endpoints, function signatures, or events the feature
  exposes or consumes.
- **Test strategy**: how each functional requirement in the spec will be
  verified.
- **Risks**: what could invalidate this plan.

Every decision must trace back to a requirement in the spec. Stop after the
plan; do not generate tasks or code.
