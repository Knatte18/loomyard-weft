---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1 (`199ed186f`): moved `TestSpawnDetachedPush_StartsNoPusherInsideATent` into the new `internal/fabricengine/spawn_test.go`,
  and dropped its header line and the `tenting` import from `broadsync_test.go`.
  `lym loom lint-tiers --base 6ee09880622104bda7cfb2b2cbec266ae4425a7f` answers ok.
  Red check: with the `tenting.Inside()` branch of `SpawnDetachedPush` disabled, the `InsideATentForksNothing` row ran and failed with `ErrSpawnUnderTest`.
- F2 (`1ca7d5247`): `PolicyFingerprint` resolves the config directory before the walk and fails on an inner link to a directory, naming it.
  The doc comment says so.
  Added the `ALinkToTheConfigDirectoryIsFollowed` subtest to `TestPolicyFingerprint`, splitting its helper to get the directory's path.
  Red check: with the walk back on the unresolved `configDir`, that subtest ran and failed on the read.
- F4 (`7e52fdc69`): applied the three wording changes.
  Also changed the matching sentence of the tenter policy watch section in `internal/dobbyengine/doc.go`, which claimed the same certain refusal.
- F5 (`3d03100e4`): added the watch to both prime-dobby lists and to the tenting paragraph of `docs/overview.md`.

`lym gate test --tier 0` over `fabricengine`, `tenting`, `beamcli` and `dobbyengine` passed before the commits.
Both red-check breaks are restored, and `git diff` is empty.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
