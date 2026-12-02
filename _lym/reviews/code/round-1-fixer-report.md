---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (`d7a9e6fda`, follow-up in a later commit): `pattern/PATTERN-config-layers.md` bullet reworded as proposed.
  The proposal's first line passed 120 characters, so the follow-up breaks it after "show,".
- F2 (`2b799ebfe`): `HeldAccount` interface comment in `internal/shuttleengine/accountkeeper.go` says it writes no row and may write only the engine's one-time machine-local seed.
  The Claude doc in `internal/shuttleengine/claudeengine/accountkeeper.go` now reads "seeding it on a machine that holds none".
- F3 (`778f4380f`): the `unlettered` slug, accounts-file row, `BriefTask`, `want` entry and doc line are gone from `TestListedAccountCells`.
  The `remapped` and `pinned` rows stay.

Red-check, `TestListedAccountCells` (tier 1, `./internal/boardcli`):
I broke `internal/hubgeom/listedaccount.go` so the letter stayed empty.
The test ran and failed: `pinned` showed `account [1]` and `remapped` showed `account [2]`, where `A` and `B` were wanted.
After the restore `git diff` was empty.
This answers the review's unverified note: the remaining rows still fail when the letter lookup is broken.

## Self-check

Four forks ran: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set. Every fork returned a report.

- fix-proposal, LOW: the F1 bullet's first line was about 134 characters. Fixed: the line is broken under 120.
- fix-consistency, observation, not a finding: the first line already ran long before the fix. Covered by the same break.
- fix-code-correctness: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
