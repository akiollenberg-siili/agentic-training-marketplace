---
name: review-spec
description: Review a feature spec against a checklist for clarity, testable acceptance criteria, edge cases, conflicts with other specs and decisions, open questions and data classification. Use when the user asks to review, check, critique or quality-check a spec before a pull request.
---

# Review a feature spec

## Checklist

Go through every item. Point to the exact section or acceptance criterion in each finding.

**Clarity**
- [ ] The problem, the target persona and the goal are stated. The goal is measurable if
      possible.
- [ ] Scope says clearly what is in and what is out.
- [ ] No vague words (*fast*, *easy*, *user-friendly*, *should*, *etc.*, *as needed*).

**Acceptance criteria**
- [ ] Every criterion uses Given / When / Then and can be tested by observing the service.
- [ ] Criteria describe behaviour, not a technical solution or a screen layout.
- [ ] The unhappy paths are covered: cancellation, no-show, double booking, errors,
      permissions, accessibility.
- [ ] Each numeric rule (time limit, maximum, count) has a value and a source.

**Consistency**
- [ ] No conflict with other specs in `specs/features/` (for example a different maximum
      booking time).
- [ ] No conflict with decisions recorded in `inbox/` or `notes/`. Where sources disagree,
      the spec says which one it follows and why.
- [ ] Fits `docs/vision.md`.

**Open questions and sources**
- [ ] Everything that is unresolved is listed under *Open questions*, with who can answer.
- [ ] Every requirement can be traced to a source.

**Data**
- [ ] `Data classification` (D1–D5) is filled in and plausible (run `data-classification-check`).
- [ ] The spec itself contains no D4–D5 data or personal ID numbers copied from the sources.

## Review format

```markdown
## Review of <spec file> — <date>

**Verdict:** Ready for PR / Needs changes / Needs a decision first

### Must fix
| # | Where | Finding | Why it matters |
|---|-------|---------|----------------|

### Should fix
| # | Where | Finding | Why it matters |
|---|-------|---------|----------------|

### Questions for the owner
- ...

### What is already good
- ...
```

*Must fix* means a builder or tester could not proceed, or the spec contradicts a decision
or contains D4–D5 data. Everything else is *Should fix* or a question.
