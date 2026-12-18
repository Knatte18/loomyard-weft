---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `f02173072`: `docs/research/test-git-call-sources.md` outcome and the `docs/research/README.md` index entry now say both after figures come from a run on tree 9c7c8085e.
  They also say later commits restored the `remove` run in the hub-mutation scenario's push-and-unwire step and moved the dobby readings test onto a template copy.
  They say no run measured either, so `internal/fabriccli`'s fall on the tree that lands is somewhat below 321.
  No new figure is given.
- F1, `_lym/landing/summary.md` (untracked, so not in the commit):
  - It names tree `9c7c8085e` for the after run and for the fabriccli census.
  - It says the measured fall of 321 is for that tree and that the fall on the tree that lands is somewhat below 321.
  - It adds the bullet about the restored `remove` run and the dobby template copy.
  - It `lym loom validate-description` passes.
- Self-check follow-ups to F1 in the same summary: the table headers name tree `9c7c8085e`, and the 684 total is qualified the same way.

No Go package changed, so no test was added or red-checked.
`lym gate test --guards` with no target passed: tier0 12374 passed, 0 failed; the guard tiers 134 and 2 passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, `summary.md` 684 total stated unqualified — fixed, qualified with the tree and the lower total on the landing tree.
- fix-proposal: LOW, `summary.md` table headers read as the change's result — fixed, headers name tree `9c7c8085e`.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
