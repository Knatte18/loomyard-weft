---
round: 3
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
        - 3
      status: resolved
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
      status: resolved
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
    - key: hubregistry-second-proc-stand-in
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 19 findings, and round 2 resolved 17 of them.
Round 3 resolved the two that remained from round 2: `areaoff-and-open-untested` (F21) and `hubdirectory-test-mixes-tiers` (F22).

The hand-written cgroup fixtures (F20, carried by F23) are open for a third round.
The operator's recordings now exist, so the fix is to copy them into testdata.

F24 is new: the F21 fix made `hubregistry` write its own fake `/proc` tree.
It moves to a shared `internal/testkit/prockit` stand-in.
