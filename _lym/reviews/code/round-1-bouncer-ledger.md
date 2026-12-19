---
round: 1
ledger:
    - key: second-resume-stop-same-halt-not-restepped
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: live-driver-strand-blocks-restep
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: resumerestep-doc-owned-elsewhere-says-pauses
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: status-spec-omits-batten-resume-stop-reading
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-omits-unrun-file-length-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: missing-root-cause-trailer
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: before-revive-ordering-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened eight findings, all still open.

The two gating ones are in `resumeRestep` (`internal/battenshed/innerrun_resumestop.go`).
The once-per-halt key repeats for a second beam stop at the same row, so that stop is never re-stepped.
A live parked llm driver strand is read as a driver at work, so the re-step waits with no end while the dobby keeps getting passes.

The six LOW ones cover a doc comment, the loom status spec, the change description (unrun test, blast radius), a `Root-Cause:` trailer and a test that does not pin the before-revive ordering.
