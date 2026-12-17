---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1** (`f83247b72`): `lymnet/spawn` gained `SetQuietLog` and `OutputQuiet`.
  `farmcaller.ProbeContext` is restored, and `runToolchain` runs a marked context's programs through `OutputQuiet`.
  The listener's anchor recheck in `internal/gatecli/farm.go` hands the marked context,
  and `cmd/lym` and the farm starter wire the quiet log to their debug level.
  `spawn.OutputQuiet` is a banned token of the tier0 spawn guard, and `PATTERN-test-speed` names it.
  The header of `netlog` names both process log functions.
- **F2** (`1c1274e29`): every error prefix in `lymnet/farmlisten/lease.go` has its space again.
- **F3** (`4ccf65503`, `31e77de2a`): the vocabulary guard scans the network module's production `.go` files,
  and `PATTERN-fabric-boundary` states that scope.
  The guard passed over the module as it stands, so no file needed rewording.
  The second commit comes from the self-check: the plan check refuses side-named members in that module too,
  with two rows in `TestCheckFabricVocabularyName`.
- **F4** (`26ec8a4bb`): the allow reason of `internal/gateslot/` says what the package does with the protocol.
- **F5** (`26ec8a4bb`): the commit carries the three `Loosened-Check` trailers.
- **F6** (`69a394885`): the file header of `lymnet/farmserve/doc.go` says `farmserve`.

## Red checks

- `TestEnforcement_FabricVocabulary`: with a side token and a retired host phrase planted in a comment of
  `lymnet/netlog/netlog.go`, `tree-scan` failed on both rules.
- `TestCheckFabricVocabularyName`: with the network module dropped from the check's scope,
  the new rows failed with 0 findings where 1 was wanted.
- `TestTierPurity_UntaggedTestsSpawnNothing`: with `spawn.OutputQuiet` planted in a comment of a tier0 test file,
  it failed naming that token.

Every break was restored, and `git diff` was empty afterwards.

No test was added for F1's log level, which is no coverage gap under the test-economy rule.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings. It left F5's set unchecked: no search over the whole range for other widened allowances.
- fix-proposal, MEDIUM, the plan check's scope left out `lymnet/`: fixed (`31e77de2a`).

## Disputed

None.

## Deferred

None.

## Rulings

None.
