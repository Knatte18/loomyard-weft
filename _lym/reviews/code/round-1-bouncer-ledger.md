---
round: 1
ledger:
  - key: summary-omits-unrun-filelength-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: cancel-at-push-admission-strands-owner-commit
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: earlier-gate-moves-own-process-pass-gate
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: summary-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: garbled-renamed-gate-test-comment
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings, none gating.

- `summary-omits-unrun-filelength-test` (F1): `_lym/landing/summary.md` does not list `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` among the tests not run.
- `cancel-at-push-admission-strands-owner-commit` (F2): `pushOwnerCommit` returns on a cancelled context without starting the background pusher.
- `earlier-gate-moves-own-process-pass-gate` (F3): the earlier `gateNetworkCalls` call also affects a pass in a process of its own; the review offers accepting that or narrowing it.
- `summary-blast-radius-understated` (F4): the merge-danger blast radius names `board` alone.
- `garbled-renamed-gate-test-comment` (F5): a test doc comment in `internal/battencli/wire_seams_test.go` does not parse.
