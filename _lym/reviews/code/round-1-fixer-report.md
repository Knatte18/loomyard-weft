---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (commit `c318d7486`), `lymnet/testkit/farmkit/farmkit.go`:
  `awaitState` now holds a `stateWatch`, which watches the parent while the record's directory is missing
  and moves to the directory once it can be watched.
  The 5 ms sleep runs only when neither can be watched.
  The doc comment states the parent watch.
  No test was added or changed, so no red check applies.
- **F2** (commit `24cbce925`), `internal/farmlive/peerservice_integration_linux_test.go`:
  `stayLinked` waits for `from+4` round lines, and its doc comment says three rounds are decided and sent.
  The finding left unverified that the wait still fails on a push in one of those rounds.
  Red check: a temporary break in `lymnet/peerservice/release.go` let a push through on the fourth weighing only.
  `AReceiverThatTrustsAnotherKeyIsSentNoRelease` ran and failed with `release pushes to the receiver = 1; want none`.
  The break was restored, and `git diff` then showed only the test file.
- **Change description**, `_lym/landing/summary.md`: updated for both fixes, and `lym loom validate-description` passed.

## Verification

- Before each commit: `lym gate test --guards` on the changed package passed, and so did the comment lint.
  For `internal/farmlive` that call ran the guard tests and vet, not the package's tier 1 tests.
- After the F2 change, tier 1 over `internal/farmlive`, `lymnet/farmserve`, `lymnet/testkit/farmkit`
  and `lymnet/peerservice`: 466 passed, 3 skipped, 0 failed.
  The 7 tests the farm skipped for a missing host capability ran on this machine.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, change description still gave the old listener-wait fallback: fixed.
- fix-code-consistency, LOW, change description still said three weighings: fixed.
- fix-proposal, MEDIUM, same listener-wait fallback text as the first consistency finding: fixed.
- fix-proposal, LOW, same weighing text as the second consistency finding: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
