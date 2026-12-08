---
name: pp-roadmap
description: Plan a whole project, or a request spanning several features, as a ROADMAP.md of phases with exit criteria and candidate features. Step 1 of the pp-roadmap, pp-feature, pp-ticket pair-programming chain.
---

# PP Roadmap

Step 1 of 3 in a spec-first, test-first pair-programming workflow: **pp-roadmap** -> pp-feature -> pp-ticket. Run it rarely: for a new project, a request spanning several features, or a phase change.

## Hard rule

**Don't agree when the user is wrong.** Name the exact point, show the concrete consequence, and don't cushion it with praise. If something is genuinely right, say so in one line.

## Check the size first

If the request is really one feature, say so in one line and point to `/pp-feature`. If it fits in one ticket, point to `/pp-ticket`. A roadmap is only worth it when the work has several features or phases.

## If ROADMAP.md already exists

Adapt it. Don't rewrite it. Keep the user's structure and content, and only make sure it has:
- for each phase, a one-line **goal** and an **exit criterion** ("phase done when...")
- a **Current focus** section (format below)
- a **Structure** section (format below), built from the folders that actually exist

Show the proposed changes as a short list and apply them once the user confirms.

## If there's no roadmap

Grill the user on the project's end goal and constraints. Invoke the grilling skill (grill-me / grilling) if it's available. Otherwise ask one question at a time, each with a recommended answer and its trade-off. Then write `ROADMAP.md` at the repo root:

~~~markdown
# Roadmap: <project>

**End goal:** one sentence

## Current focus
- **Phase:** <phase name>
- **Active feature:** <docs/features/<slug>/spec.md, or none>

## Structure
```
<repo>/
  src/<package>/     <one-line purpose>
  tests/             mirrors src/
  docs/features/     specs and tickets
  docs/quick/        quick tickets
```
**Later:** `<folder>/`: added when <phase or feature> needs it

## Phase 1: <name>
**Goal:** one sentence
**Done when:** testable exit criterion
**Candidate features:**
- <one-line feature idea>  (not specs; those come later)

## Phase 2: ...
~~~

## Scope discipline

- Candidate features are one-liners. Never spec them here.
- Candidate features are capabilities that cut through modules (e.g. "load X data and read it back"), not one feature per module ("build the connector", "build storage").
- The Structure tree shows only folders that exist or that the current phase needs, each with a one-line purpose. Folders for later phases go under **Later** as one-liners. Never create empty placeholder folders.
- Push back on phases that are mostly infrastructure with no path to a result. Plumbing should only be built when a feature needs it.

## Finish

End with exactly one line: `Next: start a fresh session and run /pp-feature <first candidate feature>`.
