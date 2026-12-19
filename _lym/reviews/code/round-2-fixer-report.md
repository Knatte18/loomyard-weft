---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report — code review, round 2

## Changes

- **F2** (commit `1edfa29d6`): `tip` in `internal/fabricengine/broadhostmerge_linux_test.go` and `commitFileAt` in `internal/fabricengine/broadsquash_test.go` call `t.Fatalf` when `refAt` returns an empty string.
  - Red-checked `TestBoltSquash_FoldsOriginAndRealignsBothClones`: with `commitFileAt` reading an absent ref, both subtests failed with `HEAD names no commit`.
  - Red-checked `TestHostMerge_StepsActOnTheOwnBranchOnly` with `--host local`, since septim skips it for want of Landlock: with `tip` reading an absent ref, its subtests failed, with `branch ... is absent` in all but the conflict subtest, which failed at `HostMergeIn()`.
  - `lym gate test --guards ./internal/fabricengine` passed.
- **F3** (`_lym/landing/summary.md`, `## Figures`): took the finding's second option.
  The before column holds the tier1 8,418 for `internal/fabricengine` and `not reported` for `internal/fabriccli`;
  7,037 and 3,391 are in prose as tier2 baselines.
  The after figures come from a local tier1 run on neve of both packages (439 passed, none skipped), which gave 5,831 and 3,016.
  The section states that the 4,209 target is missed and that about 5,400 is accepted.
  - The finding's unverified fact: the farm run of this session on septim skipped `TestHostMerge_StepsActOnTheOwnBranchOnly` for want of Landlock.
    The skip count of the 5,404 row itself was not read.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `fabriccli` after figure disagrees with the census total below it: fixed; the census is named as a separate run totalling 3,012.
- fix-proposal, MEDIUM, the figures table compared a tier2 before with a tier1 after: fixed; the table compares tier1 with tier1.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
