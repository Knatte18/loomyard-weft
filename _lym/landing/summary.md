# Run Finalize's gate over the whole tree again

This reverts 5199821a0, which narrowed Finalize's landing gate to the packages the change reaches from its merge base, at every tier,
and moved the whole-tree run to the periodic board tidy.
What a change reaches is hard to know from the import graph, so the last step before landing runs every tier over the whole tree again.
A break the reach analysis misses now stops the landing instead of surfacing later on the main branch.

## What changes

- `internal/landingshed`: Finalize narrows as it did before 5199821a0.
  It runs over the diff only when the merge-in brought no parent commits onto a tree another verify passed.
  When the merge-in brought parent commits, it narrows tier0 alone, from the task's merge base before the merge-in, and runs tiers 1 and 2 whole.
  The fixer and the fix review verify with the key's call as it is.
  The narrowing choice moves out of `finalize.go` into the new `finalize_narrowing.go`.
- `internal/gatecli`, `internal/gatecore`, `internal/gateslot` and `internal/verifytree`: the `--tier0-base` flag, `Tier0BaseShares`, `Tier0BaseCall` and `verifytree.PassesOnTree` return, with their tests.
  `gateslot.AdoptGateKey` is removed again.
- `internal/dobbyengine`, `internal/beamcli` and the board-tidy stencils: the board tidy runs the single `upkeep` call again, `UpkeepCall` in place of `UpkeepCalls`.
  The `adopt` call over the whole tree, which stood in for the landing gate, is dropped.
- The farm rig tests in `internal/gatecli` no longer name `upkeep` in their `//lym:only` marker, since every landing runs them again.
- `pattern/PATTERN-gate-slot.md`, `pattern/PATTERN-test-speed.md`, the gate template's comment and the package docs describe the gate as above.
- `docs/research/run-time-savings-study.md` and its index entry record rank 2 as declined, with the reason.

## Design decisions

- Work landed since 5199821a0 stays.
  The `darn-guards` key, its markers and its template and pattern text are kept in the two files where the revert conflicted.
  The later dobby wiring change in `internal/beamcli/dobbydeps.go` is kept as well.
- The board tidy keeps its `upkeep` step, which ran before 5199821a0 and runs the tests that need not stop a task.
  Only the parts added as a stand-in for the landing gate are dropped: the `adopt` call and the `upkeep` marker on the farm rigs.
- The revert would have grown `internal/landingshed/finalize.go` past its file-length ratchet entry.
  Moving the narrowing choice and `changeTrustsNarrowing` to `finalize_narrowing.go` shrinks it instead, and the entry is lowered to match.

## Check by hand

- No gate time was measured here.
  The landing gate's time per run returns to what it was before 5199821a0, with tier 2 run whole at every landing whose merge-in brings parent commits.
- A caller that passes `--tier0-base` to `lym gate test` works again.

## Merge danger

**Door:** two-way
**Blast radius:** gate
