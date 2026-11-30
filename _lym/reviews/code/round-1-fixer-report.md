---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report — code round 1

## What changed

All code changes are in `internal/githubclient/githubclient_test.go`; production code is unchanged.

- **F1, fixed as proposed.**
  Added the subtest "a held call whose caller deadline passed during the hold is ended only by the moved deadline" under `testing/synctest`.
  The test's doc comment states the rule, and the change description names the subtest.
  The pause-record write moved into a `writeRecord` closure that both the new subtest and `run` use.
  The subtest also asserts that the call was held, since an unheld call would end with the same error.
  - Both facts the fix left unverified hold: the record write and the marker writes run inside the bubble without stalling it
    (`lock.AcquireWriteLock` takes an uncontended `flock`, and the subtest passed),
    and the subtest fails with the filter removed.
- **F2, fixed as proposed.**
  `run` records `returned` after `Do`, and the client-timeout subtest bounds the sent deadline from above.
- **Self-check follow-up.**
  The F1 subtest now also requires the call to end at the moved deadline.
  The change description's "What changes" section now separates the fake-clock subtest from the ones that reach a server.

- **Gate repair.**
  The gate flagged a wrapped comment in the F1 subtest; it is now one sentence per line.

Commits: `e2eaa5a81` (F1, F2), `c27c43c2a` (F1, self-check follow-up) and `71905fdc3` (F1, gate repair).
`_lym/landing/summary.md` is edited and passes `lym loom validate-description`.
The package gate passes on the final tree.

### Red checks

Each ran one subtest of `TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease` on tier 0, and `transport.go` was restored afterwards.

| Subtest | Code broken | Failure |
|---|---|---|
| ended only by the moved deadline | `context.Canceled` filter removed from the `AfterFunc` | `held = true, err = context canceled` |
| ended only by the moved deadline | held deadline not moved (`held*0`) | `call ended at …00.001; want the moved deadline, …00.002` |
| client timeout runs from the release | timeout set to `rt.timeout+held` | sent deadline one minute later than return + one hour |

## Self-check

- fix-code-correctness, LOW — the new subtest passed when the call ended at the unmoved deadline: fixed.
- fix-consistency, LOW — "What changes" in the change description did not cover the new subtest: fixed.
- fix-consistency, LOW — the first design bullet cited the subtest by a truncated name: fixed.
- fix-proposal, LOW — same "What changes" gap: fixed with the one above.
- fix-affected-set, LOW — same "What changes" gap: fixed with the one above. No finding was left unchecked.

## Disputed

## Deferred

## Rulings
