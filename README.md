# claude-cofounder: Claude Code as the co-founder of a solo founder
n![claude-cofounder](docs/cover.png)

I work alone. For months, Claude Code has been my technical and strategic co-founder: it writes code, but above all it **remembers, pushes back, and stops before doing something stupid**.

This repo is the setup that makes that work, cleaned of my projects and clients. Copy it, fill in the `{{...}}`, and your co-founder starts at the next session.

## The three problems it solves

| Problem | What this setup does |
|---|---|
| **The chat forgets.** Context gets compacted and decisions taken two hours ago vanish. | `MEMORY.md`, `DEBT.md`, `BACKLOG.md` + an **hourly save** and an **end-of-session** ritual. Files are the memory, not the chat. |
| **The agent agrees with you.** "Great idea!", then it builds the wrong thing fast. | **Brutal-feedback rules** and **business books turned into questions** it must ask: "Have you talked to 3 real customers about this?", "Is this needed for the MVP?" |
| **The agent says "it should work".** | **Stop point after every step**, verify before reporting, every shortcut logged with the reason and the fix. |

## What's inside

```
CLAUDE.md          the co-founder: role, rules of engagement, build cycle, 8 books as questions
MEMORY.md          sessions, decisions, next step, open questions (template)
DEBT.md            every shortcut, with reason, impact and fix (template)
BACKLOG.md         good ideas that are not for now, each with a trigger (template)
agents/            5 sub-agents: cto, cmo, cfo, researcher, cowork (computer use)
skills/
  hourly-save/       writes the state to files every hour, before context compaction eats it
  end-session/       closing ritual: memory on file + optional Notion diary and to-dos
  distill-book/      PDF/epub -> sourced wiki pages with confidence tags (OCR for scans)
  competitor-brief/  honest competitor cards: their strengths, our weak points, verified signals only
  content-angle/     5 high-demand angles with evidence, then 10 hooks, before writing anything
  founder-post/      LinkedIn/X post in your voice, from your real work, no inflated claims
  model-radar/       open-weight model tracking: exact licence, active params, API or self-host
```

## Install

In the root of your project:

```bash
git clone https://github.com/apassannante/claude-cofounder /tmp/cofounder
cp /tmp/cofounder/{CLAUDE.md,MEMORY.md,DEBT.md,BACKLOG.md} .
mkdir -p .claude && cp -r /tmp/cofounder/{agents,skills} .claude/
```

PowerShell:

```powershell
git clone https://github.com/apassannante/claude-cofounder $env:TEMP\cofounder
Copy-Item $env:TEMP\cofounder\CLAUDE.md, $env:TEMP\cofounder\MEMORY.md, $env:TEMP\cofounder\DEBT.md, $env:TEMP\cofounder\BACKLOG.md .
New-Item -ItemType Directory -Force .claude | Out-Null; Copy-Item -Recurse $env:TEMP\cofounder\agents, $env:TEMP\cofounder\skills .claude\
```

Then open `CLAUDE.md` and replace every `{{...}}`: your name, the project, the stack, your spend threshold. Skills and agents work from `.claude/` in the project, or from `~/.claude/` for every project.

## A normal day with it

1. Session starts: Claude reads `CLAUDE.md` and the last sessions in `MEMORY.md`, and schedules the hourly save.
2. You say "let's add payments". It asks: *is it needed for the MVP? who asked for it?* If yes, it plans small steps and stops after each one.
3. It takes a shortcut to ship today: the shortcut goes to `DEBT.md` with "fix before the first paying customer".
4. Every hour, decisions and next steps are written to `MEMORY.md`. Context compaction no longer costs you anything.
5. "End session": memory updated, next step written as a verifiable action.

## The rules that matter most

- "Is this needed for the MVP?" before anything.
- Never open with "you're right". Facts, criticism, solution.
- A feature without a metric defined in advance does not go to production.
- No "it should work": verify, then say what was not verified.
- Cheap model for volume, strong model for quality. Never the other way round.

## Credits

The build cycle (define, plan, build, verify, review, ship) is the one taught by [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills): install those skills next to these if you want the full engineering method. The book questions are my own short paraphrases, not quotations.

## License

MIT.

---
Built and used daily by Alessio Passannante, founder of Nervio · Communication Sciences, University of Insubria, **110/110 cum laude with distinction** · [LinkedIn](https://www.linkedin.com/in/alessiopassannante) · [github.com/apassannante](https://github.com/apassannante)
