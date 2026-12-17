---
dispositions:
  - id: F8
    disposition: fixed
---

## Changes

All in `_lym/plan/16-farm-packages-move.md`.

- F8: removed `internal/gocmdenv#Local` from **Uses:** and added it to a new **Delete:** group.
- F8: added `internal/gocmdenv/doc.go`, `internal/gocmdenv#LocalReadOnly` and `internal/gocmdenv_test#TestPins` under **Edit:**.
- F8: the Intent now says that the root `Local` goes with its last callers, what the comments state, and which `TestPins` row is dropped and which is converted.
- F8, beyond the proposed change: `internal/gocmdenv#pinned` is in the **Delete:** group too.
  With `Local` gone its one caller is `LocalReadOnly`, which always passes `readOnly` as true, so its body moves into `LocalReadOnly`.
- The reviewer left unverified that the converted row fails once the code is broken.
  By reading `TestPins`, which compares with `slices.Equal`, and `pinned`, an output that keeps a `GOTOOLCHAIN` entry or loses the `GOFLAGS` pin differs from the wanted slice.
  Nothing was run.

`lym loom validate-plan` answers `ok: true`, with informational findings only.

## Self-check

No fork reported a finding.

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
