---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1, commit `4d933e76d`: the preamble outcome in `docs/research/farm-dotnet-live-trial.md` and the entry's outcome in `docs/research/README.md` now say the dotnet fault was traced to umask 077 and fixed, and that a shared build and the timed farm runs stay open.
- F3, F4, commit `7c395160a`: `openToEveryUser` in `internal/farmserve/provision.go` returns nil for a symlink entry; `storeToolchain` logs a warning and replaces a kept copy it cannot open with the sent distribution; both doc comments updated.
- F5, commit `0bdeed0c5`: `internal/farmserve/doc.go` names the root-mode start and the send of a kept version as repairing a closed kept copy.
- Gate: `lym gate test ./internal/farmserve` passed in tier0 (157 passed, 0 failed, 25 skipped).
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None. F2 is decision-class and held by the parent, so this report leaves it out.

## Rulings

None.
