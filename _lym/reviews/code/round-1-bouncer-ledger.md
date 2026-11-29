---
round: 1
ledger:
    - key: buildcache-bare-scoper-literal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: merge-danger-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: buildcache-no-go-command-skip-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: sweep-lists-failed-removals-as-removed
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: buildcache-gocache-off-fails-cleanup
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: buildcache-cutoff-ignores-hourly-mtime-refresh
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: buildcache-executable-directory-entries-skipped
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: cleanup-test-skipped-assertion-vacuous
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: trim-failure-path-untested-and-miscounted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: sweep-size-cap-equality-edge-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: change-description-names-another-task
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: package-doc-overstates-concurrent-build-safety
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: cleanup-help-table-columns-misaligned
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first judged round.
The gating items are the bare scoper literal in `internal/buildcache`, the untested skip on a host without the go command,
and the run-log sweep listing paths it failed to remove.
The rest are `buildcache` edge behaviour (disabled cache, mtime refresh lag, directory entries),
test strength, and wording in the change description, package doc and help text.
