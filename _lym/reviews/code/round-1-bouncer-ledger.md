---
round: 1
ledger:
    - key: tmuxrec-recordings-hand-edited
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: playoutside-unreached-replay-passes
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: playoutside-cleanup-failure-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: inventory-row-names-deleted-test-file
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised one blocker and three LOW findings.

The blocker: the stored recordings under `internal/testkit/tmuxrec/testdata/` were rewritten by hand to the `{session}` binding instead of being recorded again.
Its fix reverses the change description's stated choice not to re-record, and the review left unverified whether a re-record satisfies every existing replay test.

The LOW findings: no test fails when `PlayOutside`'s replay is never reached; no test drives its promised cleanup failure;
and a row in `docs/research/no-fake-other-modules/loom-landing.md` named a deleted test file.
