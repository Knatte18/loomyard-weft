---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The run-relay clause went in as proposed, but the self-check found that inserting it before `, with one orch prompt` made the prompt read as belonging to the stale route, so the prompt moved ahead of the stale bypass. The `lym farm` and board-write clauses are as proposed.
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- F1, `PATTERN.md`: `PATTERN-cli-cobra` gains `; `lym farm`'s modes run ahead of that root`, and `PATTERN-hub-view` gains `, board writes in process`.
  `PATTERN-run-relay` now reads `signed `RELAY`, with one orch prompt, at every level; with its tick record stale, straight to the orch.`
  That differs from the proposed placement of the stale clause (fixed differently): the proposal left `with one orch prompt` trailing the stale route.
  `PATTERN.md` measures 13,470 bytes, 2,094 under the 15,564-byte line, and `_lym/landing/summary.md` carries those figures.
  `lym loom validate-description` passes.
- F2, `PATTERN.md`: `PATTERN-dobby-runs` reads `front tasks only via `fronttask``.
- F3, `PATTERN.md`: `PATTERN-tent-exits` reads `mail to an untented strand only to its hub's orch`.
- F4, `contracts/specs/loom-discussion-spec.md` and `contracts/stencils/pattern/pattern-directive-designer.md`: the trigger now reads `would grow `PATTERN.md` past its headroom line, or grow it at all while it stands above the line`.

F1, F2 and F3 share `PATTERN.md` and form one group, with a follow-up commit for the reordering; F4 is its own commit.
No test was added or changed, so no red-check applied.
`lym gate test --guards` passed before the commits (tier0 on this machine and on the farm, tier1 guard on the farm); it was not rerun after the one-line reordering, which keeps the byte count and the entry structure.
`lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, `PATTERN.md:49` trailing `with one orch prompt` attaches to the stale route; fixed with the reordering above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
