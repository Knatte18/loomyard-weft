---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit `gateslot: fix F1`: `heldTickets` in `internal/gateslot/priority.go` now counts a file as recreated when its modification time differs from the listed file's, as well as when `os.SameFile` differs.
  The comment above it says why.
  `_lym/landing/summary.md` lost its Windows sentence and now names the modification-time check in the Gate slot probes section and the design-decisions bullet.
  No test changed: the window between the listing and the lock has no seam (F3, a `decision` finding, is held by the parent).
- F2, commit `kwinplace: fix F2`: `TestAcquireWithin` uses a buffered `givenUpReturned` that `givenUp` signals with a deferred send, and waits on it in a `select` bounded by a minute that ends in `t.Fatal`.
  Red-checked: with the `acquire(path)` call removed from `acquireWithin`, the test ran and failed at `runner_test.go:605` ("= <nil>, true, <nil>; want not taken").
  That break fails before the new `select`, so the bounded timeout path itself has no test; testing it needs an injectable bound or a minute-long wait.
  The break was restored; `git diff` showed only the intended changes, and the gate passed for `internal/gateslot` and `internal/kwinplace`.
- `lym loom lint-comments` and `lym loom validate-description` pass.

## Self-check

- fix-code-correctness, LOW: the red-check break fails before the bounded `select`, so the timeout path is untested — no change; covering it needs an injectable bound or a minute-long wait, and the finding asks for neither.
- fix-consistency, LOW: the design-decisions bullet in `summary.md` named only the file comparison — fixed, it now says "by identity and modification time".
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached me.
F3 is `decision`-class and held by the parent, so it is left out.
