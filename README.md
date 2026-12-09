# skills

My personal Claude setup: a global `CLAUDE.md` and my skills.

```
CLAUDE.md               who I am, how to talk to me, coding principles
skills/
  pp/                   pair programming: one front door, /pp
    SKILL.md            front door: detect, size, route + shared rules
    design.md           greenfield: grill → architecture → walking skeleton → roadmap
    map.md              existing code → .pp/architecture.md
    feature.md          grill → spec → tickets
    ticket.md           pseudocode → tests → code → explain-back
    templates/          now, architecture, roadmap, spec, ticket
docs/
  pp-framework.md       why pp works the way it does (decision log)
```

## pp: pair programming where I drive

I lead every design decision and every line of pseudocode. Claude grills me, proposes options, maps code, writes the tests, reviews, and types the code in build mode.

### How to use it

Type `/pp` with what you want, or just `/pp` to continue where you left off.

```
/pp fix the roll date bug in the carry signal
/pp add a CONTRACT_SPECS table for position sizing
/pp build a gamified tracker for my algo-trading work
/pp                      ← resume from .pp/now.md
/pp ticket               ← skip routing, go straight to a stage
```

`/pp` reads `.pp/now.md`, checks the repo and sizes the request, then says in one line where it's sending you. You can override it.

### Routing

**Repo state** is what `/pp` finds:

| State | Meaning |
|---|---|
| empty | no source code yet |
| undocumented | code, but nothing describes its parts and data flow |
| drifted | docs describe the architecture but disagree with the code |
| documented | `.pp/architecture.md` exists, or the project's docs match the code |

**Request size** uses the ticket rule: one behaviour, one "done when" sentence, at most 2 source files, pseudocode under ~15 lines.

| Repo state | One ticket | One feature | Several features |
|---|---|---|---|
| empty | quick ticket | design → feature | design → roadmap |
| undocumented / drifted | map (touched area) → quick ticket | map → feature | map → roadmap |
| documented | quick ticket | feature | roadmap |

### Stages

| Stage | What happens | Output |
|---|---|---|
| **design** | grill the idea → two architecture options → I pick and explain it back → walking skeleton → roadmap (big work only) | `architecture.md`, `roadmap.md` |
| **map** | read existing code at the depth the task needs → I check the map | `architecture.md` (grows over time) |
| **feature** | grill → spec → vertical-slice tickets with test cases | `features/<slug>/`, `feature/<slug>` branch |
| **ticket** | banner → pseudocode → tests go red → code → tests go green → explain-back | code, tests, commit on my OK |

### Ticket modes

| | Learn mode | Build mode |
|---|---|---|
| Pseudocode | I draft it from Claude's skeleton; back and forth until agreed | Claude drafts it; I review and edit until agreed |
| Code | Claude sends it in chat, one chunk per step; I type it | Claude writes it into the files |
| Check | typing it | explain-back: 2–3 lines on what it does |

In both modes, Claude raises any better design before code is written, and the code implements exactly the agreed pseudocode. Claude suggests a mode per ticket (learn for new concepts, build for familiar work); I can change it at the banner.

**Spike** tickets are for exploration, where the answer isn't known yet: no tests up front, and the output is a finding.

### What it creates in a project

```
.pp/
  now.md              where work stands (read first every session)
  architecture.md     diagram, parts, data flow, decisions, rules, terms, drift
  roadmap.md          phases and features (big work only)
  features/<slug>/
    spec.md
    tickets/NN-<slug>.md
  quick/<slug>.md     small tasks, bugs, spikes
```

- **My repos:** `.pp/` is committed, and the project's `CLAUDE.md` gets one line, `@.pp/architecture.md`.
- **Other people's repos:** `.pp/` goes in `.git/info/exclude` (local only), and their `CLAUDE.md` and docs are left alone.

| File | Owner | Job |
|---|---|---|
| `~/.claude/CLAUDE.md` | me | who I am, how to talk to me, simplicity rules, "use /pp" |
| project `CLAUDE.md` | repo owner | the project's own conventions |
| `.pp/` | me | my understanding of and plans for this project |

Grilling uses Matt Pocock's `grilling` skill if installed; otherwise `/pp` asks me to run `/grill-me`.

## Set up in Claude Code (Windows, PowerShell)

Clone this repo, then:

```powershell
# 1. Link the skills folder (a junction needs no admin rights)
New-Item -ItemType Junction -Path "$HOME\.claude\skills" -Target "<path to repo>\skills"

# 2. Make Claude Code load this CLAUDE.md in every project
Set-Content "$HOME\.claude\CLAUDE.md" "@<path to repo>/CLAUDE.md"
```

Step 2 uses CLAUDE.md's `@` import, so editing `CLAUDE.md` here updates every project. `synced/` (skills copied down from my claude.ai account) is gitignored.

## Use in the Claude app

Zip the `skills/pp` folder and upload it as a skill.
