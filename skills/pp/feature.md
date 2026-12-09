# Feature stage

One feature at a time. Output: a spec, a set of ticket files and a feature branch.

## 1. Read

`now.md`, `architecture.md`, and the current phase of `roadmap.md` if it exists.

## 2. Grill

Grill (see the front door's grilling rule). Settled when:
- the goal, in one sentence
- the inputs and outputs
- the edge cases
- what's out of scope
- which parts of the architecture it touches or adds

## 3. Spec

Write `.pp/features/<slug>/spec.md` from [templates/spec.md](templates/spec.md). Each decision is recorded as Spec / Suggestion / Why / Decision, so the reasoning stays next to the choice. Confirm it with the user.

## 4. Tickets

Slice the feature into vertical-slice tickets (see the ticket size rule) and write one file each at `.pp/features/<slug>/tickets/NN-<slug>.md` from [templates/ticket.md](templates/ticket.md). For each ticket:
- **Done when:** one testable sentence
- **Type:** `feature`, or `spike` for exploration whose answer isn't known yet (no tests up front; its output is a finding)
- **Mode:** suggest `learn` when the ticket introduces new concepts, `build` when it's familiar or boilerplate
- **Test cases:** you propose them: a happy path, an edge case and a failure case, each with the expected value worked out by hand and the arithmetic shown. Ask the user to confirm any domain facts the values depend on.
- **Context:** the 2–3 lines of spec decisions the ticket needs, so a fresh session can work from the ticket file alone

Present the ticket list in order and agree it with the user.

## 5. Branch and update

- Create `feature/<slug>` (see git safety).
- If the feature adds or changes parts, update `architecture.md`.
- If there's a roadmap, mark the feature as in progress.
- Update `now.md`: stage `ticket`, work = ticket 01.

End with one line: `Next: start a fresh session and run /pp`.
