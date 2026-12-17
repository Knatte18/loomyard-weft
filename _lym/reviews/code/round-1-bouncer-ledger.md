---
round: 1
ledger:
    - key: descendant-loop-gets-no-end-notice
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: go-driver-resteps-deliberate-stop
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: teardown-stop-not-classed-deliberate
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: no-test-joins-end-sequence-to-deliberate-halt
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: early-exit-stop-ignores-lym-end-mark
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: run-report-counts-deliberate-stop-as-failure
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: runproc-doc-end-account-split
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: test-fixture-old-signal-mark
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised nine findings, all open.

The gating thread is the reach of the deliberate-stop behaviour. The change works for a loop whose own record an end selects. It does not cover a loop reached as a descendant, a live Go driver that reads the stop, or the teardown path. The missing test from a real end sequence to the halt is the gap that lets the first of these pass.

The rest are local: the early-exit cause, the run report's failure tally, the change description's blast radius, the `runproc` package doc's sentence order and one test fixture.

The review rejected one point: `EndProcess` writes no notice, but it is used on orphans alone, so no later invocation reports that loop's halt.
