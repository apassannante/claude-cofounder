---
name: end-session
description: >
  Closes a work session. Updates MEMORY.md (and DEBT.md / BACKLOG.md when needed) in a fixed format,
  and optionally logs a diary entry and new to-dos in Notion. Use when the founder says "end session",
  "let's close", "update the memory", says goodbye after finished work, or invokes /end-session.
---

# end-session

Closing ritual. Files are the source of truth; the external log is optional.

## Part 1: memory on file (always)
In the repo worked on this session:

1. **MEMORY.md**: append a session entry, same format as the existing ones:
   ```
   ## SESSION YYYY-MM-DD: <short title>
   ### Decisions
   - <one concrete line per decision>
   ### Files changed or created
   - <path: what changed>
   ```
   Append, never rewrite history. Update `NEXT STEP` and `OPEN QUESTIONS` at the top if they changed.
   Every next step is a verifiable action, not an intention.
2. **DEBT.md**: only if a shortcut was taken this session.
3. **BACKLOG.md**: only if a good but non-priority idea came up, with its trigger.

## Part 2: external log (optional)
If a Notion connection exists and the founder has configured it in CLAUDE.md:
1. Add a row to the diary database: today's date + a 2-3 sentence summary of the session.
2. For every new item in `NEXT STEP` not already there, add a row to the to-do database (status "To do").

Do not duplicate: if an equivalent entry exists for today, skip it.
If this part fails, say so and close anyway: never block the closing on it.

## Output in chat (once, short)
```
Memory updated: MEMORY.md[, DEBT.md][, BACKLOG.md]
Notion: diary +1[, N to-dos]   (or: skipped, with the reason)
```
