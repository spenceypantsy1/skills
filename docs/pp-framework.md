# The pp framework: decisions and reasons

How pp came to work the way it does. Each decision records what was chosen, why, and what was rejected, so a future change to one rule can be checked against the others. Settled in a grilling session in December 2026. The skill files (`skills/pp/`) are the "how"; this file is the "why".

## The problem

I want to build things with AI while staying in the driver's seat, instead of the fully agentic style where engineers check the output but not the code. I'm a data science graduate without a software-engineering background, so I need to keep leading until I can let AI drive.

Two pain points shaped everything:
1. **Work comes in different sizes.** Sometimes it's a big idea (architecture, roadmap, features, implementation); sometimes it's a small task in an existing project.
2. **Projects come in different states.** With no architecture, one has to be designed. With one in place, possibly not mine, I want to get straight to feature work.

The design was tested against three scenarios: a greenfield project from nothing, a small task in my own repo, and a feature in a repo I didn't design.

## 1. Driver's seat

**Decision:** "Driver's seat" means I make every design decision and agree every line of pseudocode. Who types the code is a per-ticket dial:
- **Learn mode:** pseudocode back and forth until agreed; Claude sends the code in chat, one chunk per step; I type it.
- **Build mode:** Claude drafts the pseudocode; I review and edit it; Claude writes exactly that into the files.

**Why:** Leading is about decisions and understanding, not keystrokes. Pseudocode matters more than syntax: if the pseudocode is mine, the design is mine, whoever types. Typing the code gets me reps without searching for syntax.

**Rejected:** I type all code (stalls big projects). AI designs and I approve (the hands-off style I want to avoid). Learn mode where I write the code from scratch (too slow; I chose speed and reps).

## 2. The pseudocode contract

**Decision:** The agreed pseudocode is a contract. If Claude sees a better design, it raises it with the trade-off before any code exists, and I decide. Code implements exactly the agreed pseudocode.

**Why:** Claude must never quietly implement a weaker design, or quietly swap in its own. Either way I'd lose track of what the code does.

## 3. One front door

**Decision:** One skill, `/pp`. It reads `.pp/now.md`, classifies the repo, sizes the request, says the route in one line, and lets me override. `/pp <stage>` skips routing.

**Why:** Working out "is this a roadmap, a feature or a ticket?" every time was the overhead I wanted removed.

**Rejected:** Separate skills I pick myself (the old `pp-roadmap` / `pp-feature` / `pp-ticket`). An "engineering mode" agent: Claude Code supports one, but a skill plus `CLAUDE.md` does the same job with less to maintain.

## 4. One skill, several files

**Decision:** `SKILL.md` holds the front door and the rules shared by every stage. Each stage (`design.md`, `map.md`, `feature.md`, `ticket.md`) is its own file, loaded only when the front door routes there. Templates live in `templates/`.

**Why:** Shared rules are written once. A quick bug fix doesn't load the design instructions.

**Rejected:** One giant `SKILL.md` (every session pays for every stage). Several skills (shared rules copied and drifting apart).

## 5. Four repo states

**Decision:** The front door looks at docs (CLAUDE.md, AGENTS.md, ARCHITECTURE.md, README, `docs/`, decision records) and code (folder layout, dependency file, entry points, tests) and classifies the repo as **empty**, **undocumented**, **drifted** or **documented**.

**Why:** It answers "how does the AI know if an architecture is in place?" Drifted gets its own state because out-of-date docs are worse than none: the AI follows them confidently. When docs and code disagree, the code is the truth.

## 6. Routing table

**Decision:**

| Repo state | One ticket | One feature | Several features |
|---|---|---|---|
| empty | quick ticket | design → feature | design → roadmap |
| undocumented / drifted | map (touched area) → quick ticket | map → feature | map → roadmap |
| documented | quick ticket | feature | roadmap |

**Why:** A 50-line script in an empty folder doesn't need an architecture session, so empty + one ticket goes straight to a quick ticket with a 3-line `architecture.md`.

## 7. Architecture: AI proposes, I choose

**Decision:** In the design stage, Claude proposes two architectures (diagram, components table, trade-offs, recommendation). I pick or edit one and explain it back. Start with a **walking skeleton**: the thinnest version where every part exists and connects end to end. It becomes feature #1.

**Why:** Without a software-engineering background, a blank page is the wrong starting point, but choosing between concrete options still keeps me leading.

**Rejected:** I design it alone. AI designs it and I approve. A full upfront design.

## 8. Greenfield order

**Decision:** Grill the idea → architecture (walking skeleton) → roadmap.

**Why:** You can't order features well until you know what the parts are.

**Rejected:** Roadmap first. Both together in one step.

## 9. The map stage

**Decision:** For existing code, Claude maps it into `.pp/architecture.md` and I check the map before any work. Depth scales with the request: the touched area for a quick ticket; a shallow whole-repo map plus the touched area for a feature; links plus missing sections only for a well-documented repo. Each map adds to the file, so it fills in over time.

**Why:** It handles repos I didn't design, and it's how I learn unfamiliar codebases. Scaling avoids spending a session mapping a big repo to fix one bug.

## 10. The `.pp/` folder

**Decision:** All pp files live in one `.pp/` folder: `now.md`, `architecture.md`, `roadmap.md` (big work only), `features/<slug>/` and `quick/`. It's committed in my repos and excluded locally (`.git/info/exclude`) in other people's.

**Why:** pp never rewrites a project's own docs; that's the owner's call. One folder keeps my planning out of other people's repos. `.git/info/exclude` keeps it out without editing their `.gitignore`.

**Rejected:** Editing the project's docs. A separate summary file mixed in with them.

## 11. Architecture vs roadmap vs now

**Decision:**
- `architecture.md` is the **shape**: purpose, Mermaid diagram, components table, data flow, decisions, rules that aren't obvious from the code, terms, drift and open questions, links to project docs. Every project gets one.
- `roadmap.md` is the **sequence**: phases with a goal and "done when", features as one-line capabilities. Only for work spanning several features.
- `now.md` is the **pointer**: stage, work, mode, branch, next step. Read first every session.

**Why:** Shape and sequence answer different questions, and small tasks never need a sequence. `now.md` replaced the roadmap's "Current focus" because brownfield small tasks have no roadmap. A Terms section replaced a separate `CONTEXT.md` glossary.

**Rejected:** Per-folder `CLAUDE.md` files and a Structure tree in the roadmap: three places to look instead of one.

## 12. CLAUDE.md layers

**Decision:**
- Global `~/.claude/CLAUDE.md` (mine): who I am, how to talk to me, simplicity rules, "use `/pp`".
- Project `CLAUDE.md` (the owner's): read-only for pp. In my own repos it gets one line, `@.pp/architecture.md`, so every session knows the shape.
- `.pp/` (mine): my understanding of and plans for the project.

**Why:** Each layer has one job, and personal details stay out of the skill.

## 13. Grilling

**Decision:** pp uses Matt Pocock's grilling skills rather than its own. It invokes `grilling` if installed; otherwise it asks me to run `/grill-me`, which Claude can't start by itself. Each stage hands the grill its own "settled when" checklist.

**Why:** Most of my repos already have these skills. The checklist is what tells a generic grill when design is done versus when a feature is done.

**Rejected:** A `grill.md` inside pp (duplicates an existing skill).

## 14. Tickets

**Decision:** A ticket is one behaviour with a one-sentence "done when" (no "and"), touching at most 2 source files, with pseudocode under ~15 lines and at most 2–3 new concepts. Features are sliced vertically: ticket 1 is the thinnest working path from input to output. Each ticket is self-contained so a fresh session can work from it alone. Types: `feature`, `bug`, `change`, `spike`.

**Why:** Small tickets keep learn mode's chunked typing and build mode's review manageable. Vertical slices mean plumbing only gets built when a feature needs it.

## 15. Tests first

**Decision:** Claude proposes test cases (happy path, edge case, failure case) with expected values worked out by hand; I confirm domain facts. After the pseudocode is agreed, Claude writes the tests and they must go **red** (fail) before any code exists. Bugs start with a test that reproduces them. **Spike** tickets, for exploration whose answer isn't known, skip tests up front and produce a finding.

**Why:** Tests describe what a function should do, which the pseudocode already defines, so they can come before the code. Tests written after the code get biased by it: a bug's output becomes the "expected" value. A test that has failed has proven it can catch a bug. Exploration has no expected value to write down, hence spikes.

**Rejected:** Tests after code (my old habit). Designing test cases myself (not where I want to spend effort).

## 16. Explain-back

**Decision:** In build mode, before a ticket closes, I explain what the code does in 2–3 lines and Claude corrects any gaps.

**Why:** It keeps my mental model of the code accurate. In learn mode, typing the code does this job.

## 17. Sessions

**Decision:** One ticket per session. `/pp` reads `now.md`, checks the git branch, shows a banner (ticket, done-when, type, mode, status, branch) and waits for my OK. Pausing writes progress notes to the ticket and updates `now.md`.

**Why:** It keeps each session's context, and cost, small, and it makes resuming reliable.

## 18. Git safety

**Decision:** Branches are `feature/<slug>`, or `fix/<slug>` / `quick/<slug>` for quick tickets. `git status` runs before any branch change; with uncommitted changes, Claude stops and asks. Claude never stashes, resets or discards my work, commits only on my OK, and leaves merging to me.

**Why:** These rules stop me losing work I don't yet know how to get back.

## 19. Formats

**Decision:** Spec decisions are written as Spec / Suggestion / Why / Decision. Roadmap features are capabilities that cut across parts, not one feature per module. Diagrams are Mermaid.

**Why:** The spec keeps the reasoning next to each choice. Per-module features build plumbing before anything works. Mermaid renders on GitHub and is easy for the AI to edit.

## 20. Honest review

**Decision:** Claude disagrees when I'm wrong: it names the exact point, shows what breaks with a concrete input, and tags it Bug, Risk or Style.

**Why:** Agreement is worthless if it's automatic, and I can't yet spot my own mistakes reliably.
