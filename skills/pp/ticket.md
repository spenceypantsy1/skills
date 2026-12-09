# Ticket stage

One ticket per session: pseudocode → tests go red → code → tests go green → explain-back.

## 0. Quick ticket intake

When the user described a task instead of pointing at a ticket file:

1. Size it with the ticket size rule. Two or more tickets: route to the feature stage. Several features: route to the design stage's roadmap step.
2. For a bug, reproduce it first. If it won't reproduce, say so and investigate before planning a fix.
3. Write `.pp/quick/<slug>.md` from [templates/ticket.md](templates/ticket.md), with type `bug`, `change` or `spike`, a suggested mode, and test cases you propose with hand-worked expected values. A bug gets a regression test case: the input that triggers it, with the correct output.
4. Its branch is `fix/<slug>` for a bug, `quick/<slug>` otherwise.
5. In an empty repo with no `architecture.md`, write a 3-line one: purpose, the main file, how to run it.

## 1. Banner

1. Run `git branch --show-current` and compare it with the ticket's branch (the spec's for feature tickets, the ticket's own for quick tickets). On a mismatch, show both and ask whether to switch (see git safety).
2. Show the banner and wait for the user's OK:

```
Ticket:    <NN> <title>  (<feature name> | quick)
Done when: <sentence>
Type:      feature | bug | change | spike
Mode:      learn | build
Status:    <status>  (resuming: <progress note, if any>)
Branch:    <branch>  ✓
```

The user can change the mode here. If it's the wrong ticket, show the options and let them pick.

## 2. Pseudocode

- **Learn mode:** give a skeleton: the steps as headings, the inputs and outputs, 1–2 design options with a recommendation, the tricky part, and any new concept in 1–2 plain-English sentences. The user drafts the pseudocode; go back and forth until it's agreed.
- **Build mode:** draft the full pseudocode yourself. The user reviews and edits it until it's agreed.

Before agreeing, raise any better design with its trade-off and let the user decide. Write the agreed pseudocode into the ticket file and set status `pseudocode`.

## 3. Tests go red

Write pytest tests from the ticket's test cases and the pseudocode's inputs and outputs.
- Expected values come from the ticket's test cases, worked out by hand; the implementation never supplies them.
- Small hand-checkable inputs, with the arithmetic in a comment.
- Each test named for its behaviour (`test_returns_empty_frame_for_no_rows`).
- No network, broker or real cloud storage: tiny fixtures in `tests/data/` or fakes (e.g. `moto` for S3).
- `pytest.approx` for floats, `pandas.testing.assert_frame_equal` for DataFrames.

Run them (`uv run pytest <file>` or the repo's test command). Every test goes red: it fails because the code doesn't exist yet, or, for a bug, because the bug is still there. A test that passes now proves nothing; fix it. Walk the user through what each test checks in one line each.

**Spike tickets skip this step.** Instead, write down the question the spike answers and what a useful finding looks like.

## 4. Code

- **Learn mode:** send the code in chat, one chunk per pseudocode step, each chunk opening with a one-line comment saying what it does. The user types it into the files and asks about any chunk.
- **Build mode:** write the code into the files, implementing exactly the agreed pseudocode. Summarise what changed per file.

Run the tests until they go green. Review under the front door's rules; for each issue, show only that fix.

Spike: write the exploration code where the user wants it, then record the answer under Findings in the ticket. The finding is the deliverable.

## 5. Explain-back (build mode)

The user explains what the code does in 2–3 lines. Correct any gaps before closing.

## 6. Close

When tests are green (or the spike's finding is recorded) and the explain-back is done:
- set the ticket's status to `done`
- feature ticket: update the spec's Tickets table; when every ticket is done, mark the spec `done`, tick the feature in the roadmap if there is one, and tell the user the branch is ready to merge
- quick ticket: tell the user the branch is ready to merge
- suggest a commit message; commit on the user's OK
- update `now.md` to the next ticket, or to idle

End with one line: `Next: start a fresh session and run /pp`.

## Pausing

When the user stops mid-ticket, write 2–4 lines under Progress notes in the ticket (current step, what's agreed, what's left) and update `now.md`. The next `/pp` resumes from there.
