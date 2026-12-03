---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Did not use the proposed wording \"or wins the lock race after it\", which says the winner of the race refuses, and did not rest the safety argument on the driver lock alone, which an llm driver never takes. The Call doc names the bootstrap's strand and lock checks, then the lockless Go driver case, and the Spawn-error sentence is changed as proposed."
  - id: F2
    disposition: fixed-differently
    reason: "Made the proposed seam and assertion. Dropped the part that asks for a `No test seam` record if the operator prefers no seam, since the fixer has nothing recorded."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1 (`489abb1c7`, with F7): `internal/battenshed/innerrun.go`, `Call` doc states why a respawn is safe and excepts `ErrChildDriverStarting` from the hard errors.
- F2 (`197b4ee04`): `driverStartingRefusal` in `internal/loomcli/bootstrap.go`, called from `internal/loomcli/start.go`, with an assertion in `TestDispositionForHandshake`.
  Red-checked: with the returned kind swapped for the busy-driver kind, the test failed with `driverStartingRefusal("/log") kind = driver_busy; want "driver_starting"`.
- F3 (`c78dfc20b`): `internal/battenshed/deps.go`, `InnerRunDeps.Spawn` doc.
- F4 (`6bf408523`): `internal/shedrun/paths.go`, `StartDriverStartingKind` doc names `lym loom start` only.
  `internal/loomcli/resume.go` spawns the Go driver without a handshake.
- F5 (`4e328d982`): `internal/loomcli/doc.go` and `docs/overview.md` name the `driver_starting` refusal and batten's adoption.
- F6 (`a05c5967b`): folded the late-driver test into the `RunningUnconfirmedLateDriverYieldsUnconfirmed` row of `TestInnerRun_SpawnsUntilASpawnIsConfirmed`.
  The deleted test's second `Call` is covered by the `HeldDriverLockIsAdopted` row of `TestInnerRun_AdoptsARunningChildWithADriver`.
  Red-checked, which settles the fact the finding left unverified: with `&& !driverStarting` removed from the spawn-error condition, the new row failed on a hard error where it wants a Yield.
- F7 (`489abb1c7`): the late-driver yield checks `cancelErr` first.
  No test added, since the finding is not a coverage gap.

A later comment-line check found wrapped comment lines in the `Call` doc of `internal/battenshed/innerrun.go` and in `internal/loomcli/doc.go`.
Both are rewritten as one sentence per line, and so is the same kind of break in the added `driver_starting` text of `docs/overview.md`.

The gate (`lym gate test` over `internal/battenshed`, `internal/loomcli`, `internal/shedrun` and `internal/battencli`) passed after the finding fixes, after the self-check fixes and after the comment-line repair.
The red-check breaks were restored, and the working tree was clean afterwards.

## Self-check

- fix-code-correctness, LOW, respawn-safety text covers only the Go driver: fixed (`228c2e6dd`).
- fix-consistency, MEDIUM, the `Run-Shed` paragraph of `docs/overview.md` still claims idempotence against any live driver: fixed (`d0662dd96`).
- fix-consistency, LOW, the readiness paragraph of `internal/loomcli/doc.go` says every readiness refusal removes the driver strand: fixed (`710bb2a51`).
- fix-consistency, LOW, respawn-safety text covers only the Go driver: fixed (`228c2e6dd`).
- fix-affected-set, MEDIUM, the same `docs/overview.md` paragraph: fixed (`d0662dd96`).
- fix-affected-set, LOW, the long help of `lym loom start` omits `driver_starting`: fixed (`9fc56fe9d`).
- fix-proposal, LOW, respawn-safety text covers only the Go driver: fixed (`228c2e6dd`).

## Disputed

## Deferred

## Rulings
