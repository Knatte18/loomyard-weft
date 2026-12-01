---
round: 2
ledger:
    - key: areaengine-rederives-lym-config-dir
      rounds:
        - 1
      status: resolved
    - key: tests-skip-by-design-and-child-body-is-test-func
      rounds:
        - 1
      status: resolved
    - key: hand-written-proc-fixtures-no-recording
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: area-reads-cgroup-before-filter-count
      rounds:
        - 1
      status: resolved
    - key: slack-geometry-needs-bolt-record-for-area-hubs
      rounds:
        - 1
      status: resolved
    - key: deleted-scope-trim-untested
      rounds:
        - 1
      status: resolved
    - key: areaoff-and-open-untested
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: record-repository-write-unpinned
      rounds:
        - 1
      status: resolved
    - key: inside-area-machine-entry-success-untested
      rounds:
        - 1
      status: resolved
    - key: blast-radius-names-less-than-diff-breaks
      rounds:
        - 1
      status: resolved
    - key: scope-scan-fails-on-esrch
      rounds:
        - 1
      status: resolved
    - key: readpeer-leaks-pidfd
      rounds:
        - 1
      status: resolved
    - key: hubdirectory-doc-stale
      rounds:
        - 1
      status: resolved
    - key: testhubkey-tautological
      rounds:
        - 1
      status: resolved
    - key: startable-error-branches-untested
      rounds:
        - 1
      status: resolved
    - key: makecreelsocketdir-modes-untested
      rounds:
        - 1
      status: resolved
    - key: corrupt-legacy-record-row-missing
      rounds:
        - 1
      status: resolved
    - key: hubs-verb-area-listing-untested
      rounds:
        - 1
      status: resolved
    - key: stale-machine-record-wording-in-callers
      rounds:
        - 1
      status: resolved
    - key: hubdirectory-test-mixes-tiers
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 19 findings.
Round 2 resolved 17 of them; two stay open.
The area-scope cgroup fixtures are still hand-written (F20), and `areaOff`'s scope-holds-a-process branch still has no row (F21, which waits partly on F20's recording).
The F8 fix put a tier1 test beside tier0 tests in `hubdirectory_test.go`, a new BLOCKING consistency finding (F22) with a mechanical fix: move the function to `cli_test.go`.
