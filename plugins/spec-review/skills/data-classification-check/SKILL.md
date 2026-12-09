---
name: data-classification-check
description: Check a file or text against DNA's data levels D1–D5 and tell which AI tools it may be used in. Use before giving notes or transcripts to an agent, before committing a file, or when the user asks whether content is safe to put in the repository or a prompt.
---

# Data classification check

Help the user keep data in the right tools. DNA classifies data in five levels (D1–D5).
DNA's official guidelines (*Tiedonkäyttö tekoälytyökaluissa* and *Tietojen luokitteluohje*)
always take precedence over this skill. If `docs/data-classification.md` exists in the
repository, read it first.

## The rules

| Level | DNA's internal AI tools (Microsoft Copilot, Microsoft Copilot Cowork, GitHub Copilot) | External AI tools (e.g. ChatGPT, Gemini, Claude) |
|-------|------|------|
| D1 Open | Yes | Yes |
| D2 Internal | Yes | No |
| D3 Restricted | Yes, but never personal ID numbers | No |
| D4 Sensitive | No — only after a separate regulatory and security assessment | No |
| D5 Highly sensitive | No | No |

The repository counts as AI input: an agent reads everything in it.

## Steps

1. **Scan the file or text** the user names. Look especially for content that is D4 or D5,
   for example health information about a person, a person's location data, employee
   contract details, detailed system configurations or architecture diagrams, critical
   infrastructure locations, and anything under an NDA — and for personal ID numbers.
2. **Report each finding** with its location (heading or line), its likely level and why.
   **Mask the value** so it is not repeated (for example `P. V. — health information`).
3. **Give the overall level** of the file: the highest level found.
4. **Say where it may be used:** internal AI tools, external AI tools, or neither.
5. **Propose a fix** for D4–D5 content and personal ID numbers: remove it or replace it with a
   neutral description (for example "some employees need an ergonomic desk for medical
   reasons"). Apply changes only if the user asks, after naming the file you will edit.

## Output format

```markdown
## Data check: <file> — <date>
**Overall level:** D<n> — <reason>
**May be used in:** internal AI tools / external AI tools / neither

| # | Where | Level | What (masked) | Suggested fix |
|---|-------|-------|---------------|---------------|
```

## Rules

- When unsure between two levels, choose the higher one and say so. The data owner decides.
- Do not call ordinary work information a problem: an employee's name, title and work phone
  are D2, and a person's basic contact details are D3 — both fine in internal tools.
- Fictional training data is still checked as if it were real: the habit is the point.
