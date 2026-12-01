---
name: model-radar
description: >
  Updates the radar of open-weight AI models (MODEL_RADAR.md) when a model is released or updated.
  Checks the exact licence, real active parameters and actual weight availability from the primary
  source (the model card), never from memory. Use when the founder brings a new model's name or link,
  asks "anything new in models?", or invokes /model-radar.
---

# model-radar

The file is `MODEL_RADAR.md` (create it with the sections below if missing). **Read it first**: "CURRENT STATE", "DECISIONS", "VERIFICATION LOG". Do not start from zero: check what was already evaluated and rejected.

## The non-negotiable rule
A hosted API means your prompts sit on someone else's servers, under their jurisdiction. With personal data inside, that can be a GDPR problem. Downloaded weights, self-hosted, keep the vendor out of the data flow. Every entry says **API or self-host?**

## What to verify, with a source (never from memory)
1. **The exact licence.** MIT/Apache are free; custom licences must be **read**, not assumed (some forbid offering the model "as a service" to third parties).
2. **Real active parameters**, not the total: a 2T MoE can have 6B or 100B active per token. That changes the hardware.
3. **Weights downloadable today**, not "coming soon".
4. Context length, modalities, API price if declared.

## How to verify
- Web search for the announcement and the model card.
- Prefer the official model card and LICENSE file to aggregators: use aggregators only to find the card, cite the card.
- If a page shows a CAPTCHA, try the raw README/LICENSE URL. **Never solve CAPTCHAs.**

## What to write
1. Row(s) in the radar table.
2. A log entry:
   ```
   ### YYYY-MM-DD
   **Checked:** [what]
   **Found:** [model, active parameters, licence, weights yes/no]
   **Sources:** [direct links to the model card / licence]
   **Decision:** [adopted / to test / rejected, and why]
   ```
3. Update "DECISIONS" **only** when something is actually adopted, tested or rejected.
4. If a future trigger emerges, add it to "NEXT CHECK".

## Output
The new table rows + the log entry. If the conclusion is "nothing relevant", log it anyway: it saves doing the research twice.
