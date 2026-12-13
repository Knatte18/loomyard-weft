## Goal

```markdown
## Seen

`lym report cost` prices landed runs only per recipe and profile cell, as a fixed cost plus a cost per 100 lines.
It cannot say which role or model the money goes to,
so finding the next saving takes a hand-written walk over the archive tags' usage records.
Those records already hold what a split needs: each `session-*.json` carries row, role, model, tokens and `cost_usd`.

## Aim

`lym report cost` also gives the window's spend split by role and by model, and by role and model together:
for each, the runs it appears in, its total cost, its share of the window's cost and its mean cost per run.
The split reads the same runs and window as the existing cells, `--since` included,
and appears in both the JSON and the markdown output.
A fork session counts under its own role, so lens and check forks show apart from the reviewer's main session.

## Out of scope

No change to how the existing recipe and profile cells are computed.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
