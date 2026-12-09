# Architecture: <project>

**Purpose:** one sentence

## Diagram

```mermaid
flowchart LR
  A[<part>] --> B[<part>]
```

## Components

| Part | Folder | Owns | Talks to |
|---|---|---|---|
| <part> | `src/<pkg>/<module>/` | <what it's responsible for> | <other parts> |

## Data flow

<input> → <part> → <part> → <output>, in 1–3 lines.

## Decisions

- **<decision>**: <one-line why>

## Rules

Things that aren't obvious from the code.
- <e.g. raw data is read-only; new downloads go to a new dated file>

## Terms

- **<term>**: <plain-English meaning>

## Drift and open questions

- <docs say X; code does Y>
- <inferred, not confirmed: ...>

## Sources

- <links to the project's own docs>
