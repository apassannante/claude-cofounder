---
name: hourly-save
description: >
  Hourly save of the working state into MEMORY.md and BACKLOG.md, so nothing is lost when the
  chat context gets compacted. Use every hour during a session (started by a cron job at session
  start), when the founder says "save", "update memory", or right before the context is compressed.
---

# Hourly save

The chat context gets compressed and details are lost. Every hour, the state goes to files.

## At session start
Create an hourly job (session-only): `CronCreate` with cron `17 * * * *`, recurring, prompt: "Use the hourly-save skill."
If an identical job already exists (`CronList`), do not create another one.

## Every run
1. Re-read what happened since the last save (chat + files touched). Nothing new: write nothing, one line of confirmation.
2. **MEMORY.md**: under `## SESSION <YYYY-MM-DD>: <short title>` (create it at the bottom if missing) add:
   ```
   ### Update <DD/MM> <HH:MM>: <topic>
   **Decisions (founder):** ...
   **Done:** ... (files, commands, verified numbers)
   **To do:** ... (next steps, in order)
   **To think about:** ...
   **To fix (debts, bugs, risks):** ...
   ```
   Skip empty headings. Verified facts only: no "should work".
3. **BACKLOG.md**: postponed ideas, in the existing format (what / why wait / trigger). Update an existing entry instead of duplicating it.
4. One line to the founder ("Saved: MEMORY +1 block, BACKLOG +N"), then resume the interrupted work.

## Rules
- Never interrupt an edit halfway: save at the first stable point.
- No automatic commits: commit at the end of the session or on request.
- No secrets (keys, passwords) in these files, ever.
