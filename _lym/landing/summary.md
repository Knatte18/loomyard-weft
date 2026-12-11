# Narrow Finalize's gate to the merge-base diff, whole tree at tidy

Finalize's landing gate now runs every test tier over the diff from the branch's merge base with the parent, whether or not the merge-in brought parent commits.
Before, only a merge-in that brought no parent commits onto a tree another verify had passed narrowed the call.
With parent commits, tier 0 alone narrowed and tiers 1 and 2 ran over the whole tree.
Each tier now runs over the packages the change reaches and their dependents.

The whole tree no longer runs at every landing, so the board-tidy run on the main branch runs it periodically.
Its upkeep step now lists the `upkeep` call, when the gate config finds the marked tests, and the `adopt` call, once the hub declares a tier.
The board-tidy run executes each call in turn and records each failure on the board.

## Expected saving

This is an estimate from `docs/research/run-time-savings-study.md`; nothing was timed on this change.
In the week of 2026-12-05 to 2026-12-11, 511 of 565 Finalize gate calls ran tier 2 over the whole tree, at 2.0 calls a run.
Whole-tree tier 2 took a median of 259 s on the local machine and 97 s on the farm.
The 25 narrowed runs on record took 127 s and 84 s.
That is about 3.3 minutes a run at that week's host mix, and about 0.4 when every tier 2 run reaches the farm.
Only 25 narrowed runs are on record, so the ratio is rough.
If `writer-gate-runs-guards` lands first, fewer second calls remain and the saving sits nearer the low end.
The narrowing also shortens the time the parent lock is held.

## What changes

- `internal/landingshed`: `gateAndFix` sets `overDiff` whenever the finalize key has scope all and the change trusts narrowing.
  The fixer and the fix review verify with the same narrowed call, so a later pass over their tree skips its gate.
  The passed-by-another-call check and the `--tier0-base` path are gone, together with `verifytree.PassesOnTree`.
- `internal/gatecli`, `internal/gatecore` and `internal/gateslot`: the `--tier0-base` flag, `Tier0BaseShares` and `Tier0BaseCall` are removed, as nothing else calls them.
  `gateslot.AdoptGateKey` names the `adopt` key.
  The gate template and `gatecli`'s docs describe the finalize and adopt keys as above.
- `internal/dobbyengine` and `internal/beamcli`: the board-tidy prompt takes a list of upkeep calls, `UpkeepCalls`, in place of the single `UpkeepCall`.
  A key that does not render is logged and left out, so the calls that render still run.
- The upkeep and no-upkeep board-tidy stencils, `pattern/PATTERN-gate-slot.md`, `pattern/PATTERN-test-speed.md`, and the run-time savings study (rank 2 marked acted on) are updated to match.

## Design decisions

- The refusals that force a whole run are unchanged: a beam's landing, a path in `gate.risk.high_paths`, an untrusted file in the diff, and no merge base read before the merge-in.
- The narrowed call takes the diff from the branch's merge base with the parent, so parent commits merged in are part of the diff and a break between the two sides still reaches the narrowed tiers.
- Narrowing trusts the parent's tip as it stands, which includes a tip another narrowed landing made.
  The periodic whole-tree run is what catches a break the import graph could not see.
- Describe is not moved.
  It stays a row before PR-Review and Finalize, because PR-Review builds the pull request's text from the description.
  A Describe session beside Finalize would also race Finalize's merge-in, merge fixer and clean checks in the same worktree.
  That half of the study's rank 4 needs its own design and is not part of this change.

## Check by hand

- The whole-tree `adopt` call runs only at the board tidy.
  A hub whose `adopt` key is absent or does not render gets no whole-tree run, only the logged warning.
- A caller outside this repository that passes `--tier0-base` to `lym gate test` now gets an unknown-flag error.

## Merge danger

**Door:** two-way
**Blast radius:** gate
