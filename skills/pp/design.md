# Design stage

For an empty repo, or work spanning several features. Output: `.pp/architecture.md` (greenfield) and, for several features, `.pp/roadmap.md`.

When the front door routed here only for the roadmap (the repo already has an architecture), go straight to step 5.

## 1. Grill the idea

Grill (see the front door's grilling rule). Settled when:
- the problem and who it's for, in one sentence
- the system's inputs and outputs
- the 3–6 main parts, as candidates
- how data flows between them
- what is out of scope for now
- constraints: tools, budget, existing decisions, deadlines

## 2. Propose two architectures

Give two options. For each: a Mermaid diagram, a components table (part → what it owns → what it talks to), and the trade-offs in plain English (how simple, what's hard to change later). Recommend one and say why.

The user picks or edits one, then explains it back in 2–3 lines. Correct any gaps in their explanation before moving on.

## 3. Write `architecture.md`

Fill `.pp/architecture.md` from [templates/architecture.md](templates/architecture.md). Include a Terms section for domain words the project uses. Keep it to one screen.

## 4. Define the walking skeleton

The walking skeleton is the thinnest version where every part exists and connects end to end, each with trivial logic. Write it down as one sentence plus the parts it touches. It is feature #1.

## 5. Write the roadmap (several features only)

Skip this step when the work is one feature. Otherwise write `.pp/roadmap.md` from [templates/roadmap.md](templates/roadmap.md):
- phases, each with a goal and a testable "done when"
- candidate features as one-line capabilities that cut across parts ("load ES daily bars and read them back"), with the walking skeleton first
- only folders and parts the current phase needs; later ones stay as one-liners

Push back on phases that are mostly infrastructure with no visible result.

## 6. Hand off

Update `now.md`: stage `feature`, work = the first feature (the walking skeleton on a greenfield project), next step. End with one line: `Next: start a fresh session and run /pp`.
