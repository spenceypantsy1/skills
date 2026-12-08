# skills

My personal Claude setup: a global `CLAUDE.md` and my skills.

```
CLAUDE.md          who I am, how to talk to me, coding principles
skills/
  pp-roadmap/      plan a whole project
  pp-feature/      spec one feature, slice into tickets
  pp-ticket/       pair-program one ticket (or a quick ticket / bug fix)
```

## pp: spec-first, test-first pair programming

I drive (pseudocode and code); Claude navigates (plans, writes tests, reviews honestly).

| Situation | Skill | Output |
|---|---|---|
| Small task or bug fix | `pp-ticket` (quick mode) | `docs/quick/<slug>.md`, `fix/` or `quick/` branch |
| One feature | `pp-feature` | `docs/features/<slug>/spec.md` + tickets, `feature/<slug>` branch |
| Whole project | `pp-roadmap` | `ROADMAP.md` with phases and Current focus |
| Continue | `pp-ticket` | next ticket, one per session |

The skills hand off through files: `ROADMAP.md` (Current focus) → `spec.md` (Tickets table) → ticket file (status, test cases, progress notes). `pp-feature` works without a roadmap (quick feature mode).

## Set up in Claude Code (Windows, PowerShell)

Clone this repo, then:

```powershell
# 1. Link the skills folder (a junction needs no admin rights)
New-Item -ItemType Junction -Path "$HOME\.claude\skills" -Target "<path to repo>\skills"

# 2. Make Claude Code load this CLAUDE.md in every project
Set-Content "$HOME\.claude\CLAUDE.md" "@<path to repo>/CLAUDE.md"
```

Step 2 uses CLAUDE.md's `@` import, so editing `CLAUDE.md` here updates every project.

`synced/` (skills copied down from my claude.ai account) is gitignored.
