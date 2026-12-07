---
round: 2
ledger:
  - key: redfirst-dotnet-test-misses-crashed-test-run
    rounds: [1]
    status: resolved
  - key: gate-wide-shared-build-rerun-unlicensed
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-asserts-host-cause-unshown
    rounds: [1]
    status: resolved
  - key: template-shared-build-says-once-per-call
    rounds: [1]
    status: resolved
  - key: rerundelay-docs-omit-build-rerun
    rounds: [1]
    status: resolved
  - key: builddone-doc-omits-reset
    rounds: [1]
    status: resolved
---

Round 1 raised a gap in the dotnet red-first integration test's crash detection, a scope question on the gate-wide rerun of a crashed shared build, and LOW findings on the change description and docs.
Round 2 found all of them resolved except the rerun question.
The arbiter ruled that the rerun is reverted, and the round-2 review found the revert not applied: code, docs, a test step and the change description still carry the rerun.
