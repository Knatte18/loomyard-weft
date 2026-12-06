---
round: 2
ledger:
    - key: handwritten-junit-xml-stand-in
      rounds:
        - 1
      status: resolved
    - key: duplicated-venv-conftest-names
      rounds:
        - 1
      status: resolved
    - key: call-test-stands-in-fabric-export
      rounds:
        - 1
      status: resolved
    - key: green-without-every-changed-test-run
      rounds:
        - 1
      status: resolved
    - key: no-recording-for-class-parametrized-matching
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: blast-radius-too-narrow
      rounds:
        - 1
      status: resolved
    - key: verdict-test-duplicates-call-test
      rounds:
        - 1
      status: resolved
    - key: no-test-reason-drops-exit-code
      rounds:
        - 1
      status: resolved
    - key: class-decorator-not-in-test-definition
      rounds:
        - 1
      status: resolved
    - key: overview-doc-stale
      rounds:
        - 1
      status: resolved
    - key: gatecli-doc-go-over-file-length-cap
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1's ten findings are resolved except the missing recording for class, parametrized and other-module matching in `junitNamesTest`, which round 2 carries as F2 and the run's parent holds.
Round 2 adds one BLOCKING finding: `internal/gatecli/doc.go` is 1010 lines, past the 1000-line cap, and the review's fix text names the lines to shrink.
