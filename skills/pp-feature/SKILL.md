---
name: pp-feature
description: Grill one feature, write its spec with inline suggestions, and slice it into small tickets with proposed test cases. Works with or without a roadmap. Step 2 of the pp-roadmap, pp-feature, pp-ticket chain.
---

# PP Feature

Step 2 of 3: pp-roadmap -> **pp-feature** -> pp-ticket. One feature at a time; never spec more than one. The user stays in the driver's seat. Never go hands-free.

## Hard rule

**Don't agree when the user is wrong.** Name the exact point, show what breaks with a concrete input, and tag it **Bug** (wrong result or crash), **Risk** (works now, breaks later) or **Style** (clearer way exists). Don't soften a Bug or open with praise. If something is genuinely right, say so in one line.

## Context discipline

- If ROADMAP.md exists, read only its **Current focus**, **Structure** and current phase sections. Use Structure to decide where new files go.
- Read source files only when a grilling question depends on them. Don't explore the repo broadly.
- Keep replies short.

## Steps

### 0. Size and route

Decide which mode applies, tell the user in one line, and let them override:

- **ROADMAP.md exists:** place the feature under the current phase and continue normally.
- **No roadmap, request spans several features or phases:** stop. Recommend `/pp-roadmap` and say why in one line.
- **No roadmap, one standalone feature:** **quick feature mode**. Skip the roadmap. Set the spec's Phase to `none (quick feature)` and skip step 5.
- **The whole request fits in one ticket** (either way): stop and recommend `/pp-ticket` (quick ticket mode).

### 1. Grill

Invoke the grilling skill (grill-me / grilling) if it's available. Otherwise ask one question at a time, each with a recommended answer and its trade-off. Stop when the goal, inputs, outputs, edge cases and out-of-scope items are settled.

### 2. Spec

Write `docs/features/<slug>/spec.md`. Keep it short enough to skim in a minute.

```markdown
# <Feature>

**Goal:** one sentence
**Phase:** <roadmap phase, or none (quick feature)>
**Branch:** feature/<slug>
**Status:** active | done

## Decisions
### <Point>
- **Spec:** what we're doing
- **Suggestion:** what Claude recommended
- **Why:** reasoning and trade-off
- **Decision:** what the user chose

## Out of scope
- ...

## Tickets
| # | Ticket | Status |
|---|--------|--------|
| 01 | <verb> <thing> | todo |
```

Confirm it with the user before slicing.

### 3. Tickets

Write one file per ticket at `docs/features/<slug>/tickets/NN-<slug>.md`.

**Sizing:** one behaviour provable with a single "done when" sentence. It's too big if the sentence needs an "and", it brings in more than 2–3 concepts new to the user, the pseudocode would exceed ~15 lines, or it touches more than 2 source files. It's too small if it has nothing observable on its own; fold it into the ticket that needs it.

**Slice vertically:** ticket 01 is the thinnest end-to-end path (read -> compute -> output). Later tickets widen it.

**Test cases:** Claude proposes them; the user doesn't design them. Give every ticket a happy path, an edge case and a failure case. Work out each expected value by hand and show the arithmetic. Ask the user to confirm any domain facts the values depend on.

Each ticket must be **self-contained**: a fresh session should be able to work from the ticket file alone.

```markdown
# NN: <verb> <thing>

**Feature:** docs/features/<slug>/spec.md
**Done when:** <one testable sentence>
**Depends on:** <ticket numbers, or none>
**Context:** 2–3 lines of the spec decisions that matter for this ticket
**New concepts:** <each with a one-line explanation>
**Files:** <source files> + <test file>

## Test cases (confirmed)
- Happy: <input> -> <expected>  (<hand arithmetic>)
- Edge: <input> -> <expected>
- Failure: <bad input> -> <expected error>

**Status:** todo | pseudocode | coding | done

## Progress notes
(filled in by pp-ticket when pausing)
```

### 4. Branch

Create the feature branch `feature/<slug>`, matching the spec's **Branch** field.
- First run `git status`. If there are uncommitted changes, stop and tell the user. Don't stash or discard anything yourself.
- If the branch already exists, ask before switching to it.
- Commit the spec and ticket files on the new branch only if the user agrees.

### 5. Update the roadmap

Skip in quick feature mode. Otherwise set **Current focus -> Active feature** in ROADMAP.md to this spec's path. If the tickets add a new folder, add it to **Structure** (moving it out of **Later** if it was listed there).

## Finish

End with exactly one line: `Next: start a fresh session and run /pp-ticket`.
