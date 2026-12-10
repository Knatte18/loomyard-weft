# Render heddle into one Bolt file per target, HEDDLE.md an index

`heddle-files-per-target` · Note · enhancement, heddle

Depends on: [`orch-prompt-in-bolt`](design-orch-prompt-in-bolt.md)

## What was seen

Bolt's `HEDDLE.md` renders every heddle entry of every target in one file:
the agents-file rules, the orch-prompt entries, the board-policy rules and the Claude settings,
so the operator reading one kind has to pick it out of the others.
`orch-prompt-in-bolt` adds `ORCH.md`, the orch's whole system prompt, beside it.

## Idea (operator, 2026-12-10)

Render one file per thing a reader looks for, each beside the others in Bolt:

- `ORCH.md`: the orch's system prompt, as `orch-prompt-in-bolt` builds it.
- One file for what a worktree's `CLAUDE.local.md` and `AGENTS.override.md` receive.
- One file for the board-policy skill as rendered, lym's text and the hub's rules.
- One file for the Claude settings entries.

`HEDDLE.md` becomes a short index naming each file and which heddle entries feed it, by slug, layer and order.
Each file is rendered again whenever its sources change, as `HEDDLE.md` is now.

## Operator decision (2026-12-10)

Once `orch-prompt-in-bolt` lands, the orch promotes this note to a darn task with profile `light` and releases it without asking.
