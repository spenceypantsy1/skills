---
name: pp-ticket
description: Work one ticket as a pair, or a small task or bug fix as a quick ticket: Claude sketches, the user writes pseudocode, Claude writes tests, the user writes code, then honest review. Step 3 of the pp chain.
---

# PP Ticket

Step 3 of 3: pp-roadmap -> pp-feature -> **pp-ticket**. One ticket per session.

Driver–navigator pair programming: the user drives (writes the pseudocode and the code); Claude navigates (sketches, writes the tests, reviews). The goal is working code AND the user understanding every line.

## Hard rule

**Don't agree when the user is wrong.** This is the most important rule in this skill.
- Name the exact line that's wrong.
- Show what breaks, using a concrete input ("if the DataFrame is empty, line 4 raises IndexError").
- Tag it **Bug** (wrong result or crash), **Risk** (works now, breaks later) or **Style** (clearer way exists).
- Don't soften a Bug into a suggestion. Don't open with praise.
- If it's genuinely right, say so in one line and move on. Don't invent problems.

## Pick the ticket

1. **The user named a ticket:** use it.
2. **The user described a task** (a bug, a small change) instead of naming a ticket: use quick ticket mode (below).
3. **Neither:** read **Current focus** in ROADMAP.md to find the active spec, read its Tickets table, and take the first ticket that isn't done and whose dependencies are done. If there's no roadmap or no active feature, ask what to work on.
4. If the ticket's Progress notes aren't empty, resume from them.

## Quick ticket mode

For small tasks and bug fixes. Quick tickets sit outside the roadmap, whether or not one exists.

1. **Size it.** One ticket = one behaviour provable with a single "done when" sentence, touching at most 2 source files, with pseudocode under ~15 lines.
   - Needs 2+ tickets: stop and recommend `/pp-feature`.
   - Spans several features: stop and recommend `/pp-roadmap`.
2. **For a bug, reproduce it first.** If you can't reproduce it, say so and investigate before planning a fix.
3. **Write the ticket** at `docs/quick/<slug>.md` and confirm it with the user:

```markdown
# <verb> <thing>

**Type:** bug | change
**Branch:** fix/<slug> (bug) or quick/<slug> (change)
**Done when:** <one testable sentence>
**Context:** what's wrong or what's needed, in 2–3 lines
**New concepts:** <each with a one-line explanation>
**Files:** <source files> + <test file>

## Test cases (confirmed)
- Happy: <input> -> <expected>  (<hand arithmetic>)
- Edge: <input> -> <expected>
- Failure: <bad input> -> <expected error>
- (Bug) Regression: <input that triggers the bug> -> <correct output>

**Status:** todo | pseudocode | coding | done

## Progress notes
```

   Propose the test cases yourself, with expected values worked out by hand. For a bug, the regression test must fail now and pass once the bug is fixed.
4. **Create the branch** from the ticket's Branch field. Run `git status` first; if there are uncommitted changes, stop and tell the user.
5. Continue with the banner and the steps below.

## Check the branch, then confirm (before any other work)

1. Run `git branch --show-current` and compare it with the **Branch** field (the spec's, or the quick ticket's).
   - If they don't match, stop. Show both names and ask whether to switch.
   - Run `git status` before switching. If there are uncommitted changes, don't switch; tell the user and let them decide. Never stash, reset or discard changes yourself.
2. Show this banner and wait for the user's OK:

```
Feature:   <feature name> (<spec path>), or quick ticket
Ticket:    <NN> <title>
Done when: <done-when sentence>
Status:    <status>  (resuming: <progress note, if any>)
Branch:    <branch>  ✓ matches
```

3. If the user says it's the wrong ticket, show the spec's Tickets table and let them pick. Then re-check and show the banner again.

Do nothing else until the user confirms the banner.

## Context discipline

- Read **only** the ticket file and the files it lists. Read the spec only if the ticket's Context line isn't enough. Don't explore the repo.
- Keep replies short. Show only the changed lines when reviewing.
- One ticket per session. When it's done, stop and tell the user to start a fresh session.

## Steps

### 1. Skeleton

Give the steps as bullet headings, the inputs and outputs, and 1–2 design options with a recommendation. Flag the tricky part. Explain any new concept from the ticket in 1–2 sentences. **Don't write the full pseudocode.**

### 2. User pseudocode -> review

The user drafts the full pseudocode. Review it under the hard rule against the "done when" and the test cases. Iterate until it's right, then set Status to `pseudocode`.

### 3. Tests (Claude writes them)

Write pytest tests from the ticket's confirmed test cases.
- Expected values come **only** from the ticket's test cases, never from running or reading the implementation.
- Use small hand-checkable inputs. Put the arithmetic in a comment.
- Name each test for its behaviour (`test_returns_empty_frame_for_no_rows`).
- Never call the network, a broker or real cloud storage. Use tiny fixtures in `tests/data/` or fakes (e.g. `moto` for S3).
- Use `pytest.approx` for floats and `pandas.testing.assert_frame_equal` for DataFrames.

Run the tests (`uv run pytest <test file>`, or the repo's own test command) and confirm they fail. If one passes before the code exists (or, for a bug, before the fix), it isn't testing anything: fix it. Walk the user through the test file briefly so they know what "passing" means.

### 4. Code outline

Give function signatures with type hints, docstrings and `# TODO` comments mapping to the agreed pseudocode. **No implementation bodies.** For a bug fix, point to the lines that need changing instead. Set Status to `coding`.

### 5. User code -> review

The user writes the code. Run the tests, then review under the hard rule. For each issue, show only the fix for that issue; don't rewrite the user's code. Explain anything the user got stuck on, tied to their own code. Write a full implementation only if the user explicitly asks.

### 6. Close

When the tests pass and the user can explain the code:
- Set the ticket's Status to `done`.
- Feature ticket: update the spec's Tickets table. If every ticket is done, set the spec's Status to `done`, set **Active feature** in ROADMAP.md to none (if there's a roadmap), and tell the user the branch is ready to merge.
- Quick ticket: tell the user the branch is ready to merge.
- Suggest a commit message. Commit only if the user agrees. Merging is the user's call.
- End with exactly one line: `Next: start a fresh session and run /pp-ticket` (or `/pp-feature <next candidate>` if the feature is finished).

## Pausing mid-ticket

If the user stops early, write 2–4 lines under **Progress notes** in the ticket file: the current step, what's agreed, and what's left. The next session resumes from there.
