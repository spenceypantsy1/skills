# skills

My personal Claude skills.

## pp: spec-first, test-first pair programming

A three-step workflow where I drive (write the pseudocode and the code) and Claude navigates (plans, writes tests, reviews honestly).

| Skill | When | Output |
|---|---|---|
| `pp-roadmap` | Rarely: new project or phase change | `ROADMAP.md` with phases, exit criteria, Current focus |
| `pp-feature` | Starting a feature | grilling → `docs/features/<slug>/spec.md` → tickets → `feature/<slug>` branch |
| `pp-ticket` | Once per ticket, fresh session each time | skeleton → my pseudocode → Claude's tests → my code → review |

The skills hand off through files: `ROADMAP.md` (Current focus) → `spec.md` (Tickets table) → ticket file (status, test cases, progress notes).

## Use in Claude Code

Link this repo into Claude Code's personal skills folder (PowerShell, no admin needed):

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills" -Target "<path to this repo>"
```

`synced/` (skills copied down from my claude.ai account) is gitignored.

## Use in the Claude app

Upload each skill folder as a ZIP under the app's skills settings.
