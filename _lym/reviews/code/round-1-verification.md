---
round: 1
entries:
  - key: rust-run-source-links-every-held-crate
    status: closed
    finding: F1
    reason: "20971db76: cargoLockDependencies.prepareRun (internal/farmserve/rust.go) links only the lease's named crates held whole; the dependencies travel connection.go -> runSession -> runnerRequest and runner.go filters them by LanguageIn; rust_test.go has the AHeldCrateTheRunDoesNotNameIsLeftOut row"
---
