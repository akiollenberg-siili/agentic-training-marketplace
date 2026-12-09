---
name: write-feature-spec
description: Draft or update a feature specification with a clear problem, scope, testable Given/When/Then acceptance criteria, data classification and open questions. Use when the user wants to create, draft, write or update a feature spec, usually in specs/features/.
---

# Write a feature spec

A feature spec says **what** the service must do and **why**, clearly enough that a team
can build and test it without guessing. It is not a design or a technical plan.

## Steps

1. **Pick the template.** Use `templates/feature-spec.md` from the repository if it exists;
   otherwise use `template.md` next to this skill.
2. **Confirm the basics with the user** before drafting:
   - the feature name and the problem it solves
   - the primary persona (check `docs/personas/`)
   - the sources to use (files in `inbox/`, `notes/`, `docs/`)
   - related existing specs in `specs/features/`
   Ask only for what you cannot find in the repository.
3. **Read the sources** and check them for D4–D5 data or personal ID numbers before using them.
4. **Draft the spec.**
   - Write each acceptance criterion as Given / When / Then, observable from the outside.
   - Aim for 3–8 acceptance criteria. If you need many more, suggest splitting the feature.
   - Cover the unhappy paths too: cancellations, no-shows, conflicts, accessibility.
   - Name the source for each requirement in the *Sources* section.
   - Set `Data classification` (D1–D5) for the data the feature handles, and say why.
   - Put everything you could not confirm under *Open questions* — never guess.
5. **Check consistency** with existing specs and decisions. If the new spec contradicts
   one, say so and list it as an open question.
6. **Tell the user the file name** (`specs/features/<feature-name-in-kebab-case>.md`) and
   wait for their go-ahead before saving. Always save with `Status: Draft`.
7. **Finish with a summary:** what was written, the open questions, and a suggestion to have
   it reviewed (for example with the `spec-reviewer` agent) before opening a pull request.

## Rules

- Requirements, not solutions: "The user can see which desks are free" rather than
  "Show a green map pin".
- Avoid vague words such as *fast*, *easy*, *user-friendly*, *should* or *etc.* — make them
  measurable or move them to open questions.
- Never change `Status` to `Approved`. Approval happens when a human reviewer approves the
  pull request and it is merged.
