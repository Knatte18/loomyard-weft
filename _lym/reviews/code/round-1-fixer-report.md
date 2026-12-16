---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, fixed as proposed (`5d1303bf0`): `internal/tenting/tenting.go` package doc now says no non-interactive bash it starts on a socket reads `~/.bashrc`.
  The sentence is split in two so the comment lint accepts it.
  The first line of the `innerShellEnv` doc in `internal/tenting/shelllevel.go` now says "non-interactive bash".
- F1, twins found by the self-check (`f37a47626`): the same broad claim in `internal/shuttleengine/doc.go` and `docs/overview.md` now says "non-interactive bash … on a socket".
- Comments and docs only, so no test was added and none needed a red-check.
  `lym gate test --guards ./internal/tenting` passed before the final rewrap, and `lym loom lint-comments` passed after each edit.
  `go vet ./internal/shuttleengine` compiles.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: `internal/shuttleengine/doc.go:199` and `docs/overview.md:840` keep the broad "no bash" claim. Fixed as proposed (`f37a47626`).
- fix-proposal, LOW: the same two twins. Duplicate of the finding above, fixed with it.
- All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
