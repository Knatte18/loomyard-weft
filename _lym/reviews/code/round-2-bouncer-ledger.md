---
round: 2
ledger:
  - key: summary-omits-unrun-filelength-test
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cancel-at-push-admission-strands-owner-commit
    rounds: [1]
    status: resolved
  - key: earlier-gate-moves-own-process-pass-gate
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: summary-blast-radius-understated
    rounds: [1]
    status: resolved
  - key: garbled-renamed-gate-test-comment
    rounds: [1]
    status: resolved
---

Round 1 raised five findings and round 2 carries two of them; none has been gating.

- `summary-omits-unrun-filelength-test`: `_lym/landing/summary.md` still does not list `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` among the tests not run.
  The fixer disputed it, and the reviewer kept it open because the gate account credits no passing verify call with that test.
- `earlier-gate-moves-own-process-pass-gate`: the arbiter ruled on 2026-12-19 to narrow the early `gateNetworkCalls` call in `armAt` to an in-process pass and restore the call at the top of `wire`.
  The review finds neither done at HEAD.
- The cancelled-push, blast-radius and test-comment findings are resolved.
