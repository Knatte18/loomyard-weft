---
round: 1
ledger:
    - key: rust-run-source-links-every-held-crate
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: concurrent-crate-fetch-shares-archive-path
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unpack-crate-drops-non-regular-entries
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farmlisten-kind-docs-omit-rustup-cargo-lock
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: trim-comments-omit-rust-crates
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 found no missing or unrequested scope.
The one blocking defect is in the farm's per-run cargo directory source, which takes its crate set from the whole shared cache instead of the run's lock.
Its fix is marked `design-wrong` because it changes the `prepareRun` interface and needs a new way to carry the run's dependencies to the runner process, which the review left to the fixer.
The rest are local: two crate fetch and unpack defects in `internal/farmlisten/cargolock.go`, and stale comments in `farmlisten` and `farmserve/trim.go`.
Behaviour of cargo and cargo-nextest is still unverified by any run or documentation read.
