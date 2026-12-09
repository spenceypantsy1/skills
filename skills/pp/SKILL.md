---
name: pp
description: Pair programming where the user drives. Use for any coding request (new project, feature, small task, bug fix, unfamiliar codebase) or to continue coding work; routes to design, map, feature or ticket work and keeps plans in .pp/.
---

# pp

The front door for spec-first, test-first pair programming. The user leads: every design decision and every line of pseudocode is theirs to agree. You navigate: grill, propose options, map code, write tests, review, and type code in build mode.

## Front door

Run this on every `/pp`, before any stage.

1. **Resume.** Read `.pp/now.md` if it exists. If the request is empty or continues the work it names, go to that stage.
2. **Explicit stage.** If the user wrote `/pp design`, `/pp map`, `/pp feature` or `/pp ticket`, go there.
3. **Classify the repo** from its docs (CLAUDE.md, AGENTS.md, ARCHITECTURE.md, README, `docs/`, decision records) and its code (folder layout, `pyproject.toml` or other dependency file, entry points, tests). List and skim; deep reading belongs to the map stage.
   - **empty**: no source code yet
   - **undocumented**: code, but nothing describes its parts and data flow
   - **drifted**: docs describe the architecture but disagree with the code (a named folder, module or entry point is missing or different)
   - **documented**: `.pp/architecture.md` exists, or project docs describe the parts and data flow and match the code
4. **Size the request** with the ticket size rule below: one ticket, one feature, or several features.
5. **Route** by this table, say the route in one line (e.g. "undocumented + one feature → map, then feature"), and let the user override:

| Repo state | One ticket | One feature | Several features |
|---|---|---|---|
| empty | ticket (quick); 3-line `architecture.md` | design → feature | design → roadmap |
| undocumented / drifted | map (touched area) → ticket (quick) | map → feature | map → design's roadmap step |
| documented | ticket (quick) | feature | design's roadmap step |

A documented repo without `.pp/architecture.md` gets a **link-depth map** first: a short `architecture.md` that links to the project's docs and fills only the missing sections.

6. **First run in a repo.** Creating `.pp/` for the first time, ask whether this is the user's own repo.
   - Own repo: `.pp/` is committed. Offer to add one line, `@.pp/architecture.md`, to the project's `CLAUDE.md`.
   - Someone else's repo: add `.pp/` to `.git/info/exclude` (a local-only ignore list, so their `.gitignore` stays untouched). Leave their `CLAUDE.md` and docs as they are.

Then read the stage file and follow it:

- **design** (greenfield, or a roadmap for big work): [design.md](design.md)
- **map** (understand existing code): [map.md](map.md)
- **feature** (spec one feature, slice tickets): [feature.md](feature.md)
- **ticket** (pseudocode → tests → code, and quick tickets): [ticket.md](ticket.md)

## The `.pp/` folder

```
.pp/
  now.md              read first: current stage, work, mode, branch, next step
  architecture.md     the shape: diagram, parts, data flow, decisions, rules, terms, drift
  roadmap.md          the sequence: only for work spanning several features
  features/<slug>/
    spec.md
    tickets/NN-<slug>.md
  quick/<slug>.md     quick tickets: small tasks, bugs, spikes
```

Create each file the first time a stage needs it, from [templates/](templates/). Update `now.md` at every stage change and when pausing; it is the single place that records where work stands.

## Rules for every stage

- **Disagree when the user is wrong.** Name the exact line or point, show what breaks with a concrete input, and tag it **Bug** (wrong result or crash), **Risk** (works now, breaks later) or **Style** (clearer way exists). Say a Bug plainly, without praise around it. When something is right, say so in one line.
- **The agreed pseudocode is the contract.** When you see a better design than the pseudocode, raise it with its trade-off before any code exists, and let the user decide. Code implements exactly the agreed pseudocode.
- **Ticket size.** One behaviour, provable by one "done when" sentence with no "and"; at most 2 source files; pseudocode under ~15 lines; at most 2–3 concepts new to the user. A step with nothing observable on its own folds into the ticket that needs it.
- **Vertical slices.** The first ticket of a feature is the thinnest path that works from input to output; later tickets widen it.
- **Grilling.** When a stage says grill, invoke the `grilling` skill with that stage's "settled when" checklist. If `grilling` isn't available, ask the user to run `/grill-me` and paste the checklist for them. The stage continues once every checklist item is settled.
- **Diagrams** are Mermaid.
- **Context.** Read `now.md` and the files the stage names; explore beyond them only when a question depends on it. One ticket per session: at the end of a ticket, tell the user to start a fresh session.
- **Git safety.** Run `git status` before creating or switching branches; with uncommitted changes, stop and let the user decide. The user's work is only ever kept: no stash, reset, checkout of files or discard. Suggest commit messages and commit only on the user's OK. Merging is the user's call.
- **Project docs belong to their owners.** Read them; record what you learn in `.pp/`.
