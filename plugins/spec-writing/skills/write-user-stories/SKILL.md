---
name: write-user-stories
description: Break a feature spec into user stories in the form "As a <persona>, I want <goal>, so that <benefit>", each linked to the spec's acceptance criteria. Use when the user asks for user stories, a backlog or to split a feature into smaller pieces.
---

# Write user stories

Turn a feature spec into small, independent user stories the team can discuss and plan.

## Steps

1. **Read the feature spec** the user points to. If it has no acceptance criteria yet,
   suggest finishing the spec first with `write-feature-spec`.
2. **Use the template** `templates/user-story.md` from the repository if it exists.
3. **Write one story per user goal:**
   - *As a* <persona from `docs/personas/`>, *I want* <goal>, *so that* <benefit>.
   - List which acceptance criteria (AC-1, AC-2 …) the story covers.
   - Add notes or questions if something is unclear.
4. **Check each story with INVEST:** Independent, Negotiable, Valuable, Estimable, Small,
   Testable. Flag the stories that fail a check and suggest how to fix them.
5. **Check coverage:** every acceptance criterion should belong to at least one story. List
   any that do not.
6. **Ask where to save the stories:** as a *User stories* section at the end of the spec,
   or as a separate file `specs/features/<feature-name>-stories.md`. Wait for the answer.

## Output format

```markdown
### US-1 — <short title>
As a <persona>, I want <goal>, so that <benefit>.
Covers: AC-1, AC-2
Notes: ...
```

## Rules

- Write from the user's point of view. No technical tasks ("build an API") as stories.
- Use the personas defined in the repository; do not invent new ones without asking.
