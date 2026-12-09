---
name: process-meeting-notes
description: Turn a raw meeting note, interview or workshop note into structured notes with decisions, requirement candidates, open questions and actions. Use when the user asks to summarise, process, structure or extract requirements from notes, typically files in inbox/.
---

# Process meeting notes

Turn raw notes into something a team can review and build requirements from — without
losing nuance or upgrading discussion into decisions.

## Steps

1. **Read the note** the user points to. If they did not name one, list the files in
   `inbox/` and ask which one.
2. **Check the data first.** Look for data at DNA levels D4–D5 (for example health
   information about a person, location data, employee contract details) and for personal
   ID numbers. If you find any, stop. Tell the user what kind of data it is and where
   (heading or line), without repeating the value. Offer to continue with that content left
   out. Ordinary work details such as an employee's name, title and work phone (D2) are fine.
3. **Structure the content** using the format below. Every item points to where it came from
   in the note (a heading or a short paraphrase).
4. **Flag uncertainty.** Mark anything unclear with `(?)` and list it under open questions.
5. **Show the result in the chat.** Save it as a file only if the user asks — by default to
   `notes/<same-date-and-topic-as-the-source>.md`.

## Output format

```markdown
# <Meeting or interview title> — processed notes
Source: inbox/<file>.md · Processed: <date>

## Summary
Two to four sentences.

## Decisions
Only things the note explicitly says were decided, with who decided.
- ...

## Requirement candidates
| # | Need | Who needs it | Source |
|---|------|--------------|--------|

## Open questions
- ...

## Actions
| Action | Owner | Due |
|--------|-------|-----|
```

## Rules

- A wish, an idea or a complaint is a *requirement candidate*, not a decision.
- If two people in the note disagree, record both views.
- Keep the original language of quotes; write the rest in English.
