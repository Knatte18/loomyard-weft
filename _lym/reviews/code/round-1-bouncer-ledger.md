---
round: 1
ledger:
  - key: redfirst-dotnet-test-misses-crashed-test-run
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gate-wide-shared-build-rerun-unlicensed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: summary-asserts-host-cause-unshown
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: template-shared-build-says-once-per-call
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: rerundelay-docs-omit-build-rerun
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: builddone-doc-omits-reset
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised a gap in the dotnet red-first integration test's crash detection, which covers a crashed build only.
It also asked whether the gate-wide rerun of a crashed shared build is in the task's scope, a call the review leaves to the run's parent.
The rest are LOW: an unshown claim about the crash's cause in the change description, and docs that lag the build rerun.
