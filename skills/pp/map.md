# Map stage

For existing code: understand it and record it in `.pp/architecture.md` before changing it. The map also teaches the user the codebase.

## Depth

Match the depth to the route the front door chose:

| Route | Depth |
|---|---|
| → quick ticket | **Touched area**: only the modules the ticket will read or change |
| → feature or roadmap | **Shallow whole + touched area**: every part, entry point and the data flow at one line each, plus the area the feature touches in detail |
| documented, no `architecture.md` | **Link**: link the project's docs, fill only the sections they lack |

Each map adds to `architecture.md`; the file fills in over time.

## 1. Read

Read in this order, stopping at the depth above: the project's docs, the folder layout, the dependency file, entry points (the files that get run), tests, then the modules in the touched area.

## 2. Write

Fill or extend `.pp/architecture.md` from [templates/architecture.md](templates/architecture.md):
- link the project's own docs under Sources
- the code is the truth: where docs and code disagree, record it under Drift ("README says X; code does Y")
- put anything you inferred but couldn't confirm under Open questions

## 3. Walk the user through it

Show the diagram and a plain-English tour of 3–5 lines: what the parts are, and how data moves through the touched area. The map is done when the user confirms it or their corrections are recorded.

## 4. Hand off

Update `now.md` with the next stage.
- Next is a quick ticket: continue to [ticket.md](ticket.md) in this session.
- Next is a feature or roadmap: end with `Next: start a fresh session and run /pp`.
