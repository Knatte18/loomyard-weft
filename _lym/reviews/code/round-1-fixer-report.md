---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "WatchPathsFacts carries KeyScope and HasTargets as proposed, but the condition is an exported method WatchPathsFacts.Narrows that the shell calls before it reads the change. Returning no shares alone would have made every non-narrowing call, such as the release call, read the diff first."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Added the proposed env, parallel and timeout_min, and also counter go-json and all_targets ./..., which the load requires of a tier whose command holds {test_targets} (internal/gateslot/tiers.go: checkTierCounter and the AllTargets check), so the config as summarized would have been refused."
  - id: F8
    disposition: fixed-differently
    reason: "Besides renaming rankKey to key, the warning template changed from 'the key keeps <kept>' to 'the key <outcome>', since no phrase passed as the last argument alone could remove the word keeps."
---

## Changes

- F2: `docs/benchmarks/running-tests.md` and `pattern/PATTERN-test-speed.md` name the `tier5` release tests as the exception to the tier rules.
- F3 (fixed differently): the narrowing condition moved into `gatecore` as `WatchPathsFacts.Narrows`; `gatecli`'s `withWatchPathTiers` fills the facts.
  `TestWatchPathsShares` has rows for a key of scope all, explicit targets and a call without `--gate`, and its narrowing rows cover scopes own, diff and card.
- F4: `WatchPathsTier.NoCarry` gives an untouched tier the whole share and its own line; the `watch_paths` texts say so.
- F5: `docs/overview.md` and `docs/gate-farm.md` say the deploy signs only when the release gate passes.
- F6: the deploy's way forward names both a missing `gates.release` and a failed test.
- F7 (fixed differently): `_lym/landing/summary.md` lists the full `tiers.tier5` settings. It passes `lym loom validate-description`.
- F8 (fixed differently): the merge-base and changed-files warnings say the change is matched against a key and state the outcome.

Red check: with `Narrows` returning true and the `NoCarry` case disabled, `lym gate test --tier 0 ./internal/gatecore -- -run TestWatchPathsShares` failed on these rows:
`AKeyOfScopeAllLeavesTheTierAsItIs`, `ExplicitTargetsLeaveTheTierAsItIs`, `ACallWithoutAGateKeyLeavesTheTierAsItIs` and `ATierThatKeepsNothingCarriedRunsWholeOnAnUntouchedChange`.
The breaks are restored and `git diff` was empty afterwards.

The last `lym gate test --guards` call passed; it ran before the last commit, on the same tree.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the summary's `watch_paths` bullet omits `--no-carry` and `carry: false`: fixed as proposed.
- fix-code-consistency, LOW, the tier table and `running-tests.md` say a task key runs `tier5` only on a matched change: fixed as proposed.
- fix-proposal, LOW, `running-tests.md` says each opt-in tier gates its own substrate: fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
