---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer-report, round 1

## Changes

Commit `d67674f75` fixes F1 and F2 together, since both change `internal/planparser/renumber.go`.

- F1: every text that describes frozen references now says a reference there keeps the numbering it was written with, which can be older than the numbering before the call.
  Each also says `frozen_mentions` lists the lines the call would otherwise have rewritten or reported, so a line an earlier call left stale can be missing.
  Sites: `contracts/specs/loom-plan-spec.md`, both `--help` texts in `internal/loomcli/renumber.go`, `internal/loomcli/doc.go`, and the `FrozenMentions` sentence of the `RenumberResult` doc in `internal/planparser/renumber.go`.
- F2: the `ProseMention` doc comment now describes one plan line a renumber left holding a card reference it did not rewrite, with `Text` the line as the renumber leaves it.

No test changed, so no red-check applies.
Tier 0 and tier 1 of `lym gate test --guards` over `internal/planparser` and `internal/loomcli` passed before the last comment-only edit.
`lym loom lint-comments` reports `ok: true` after it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
