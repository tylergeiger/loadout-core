---
description: Create or update a feature specification from a natural-language description. Adapted from github/spec-kit (MIT).
---

You are writing a feature specification. The user's description: ${input}

1. Derive a short kebab-case feature name and create `specs/<feature-name>/spec.md`
   (update it if it already exists).
2. Write the spec for business and product readers — no tech stack, no APIs,
   no code. Sections:
   - **Overview**: the problem and who has it.
   - **User scenarios**: given/when/then acceptance scenarios for the primary
     flows, including at least one failure or edge case.
   - **Functional requirements**: numbered, testable statements (FR-1, FR-2, …).
   - **Key entities**: the nouns of the domain and their relationships.
   - **Out of scope**: what this feature explicitly does not do.
3. Mark every guess with `[NEEDS CLARIFICATION: question]` instead of
   inventing an answer. List all such markers at the end and ask the user to
   resolve them.
4. Do not start planning or implementation; stop after the spec.
