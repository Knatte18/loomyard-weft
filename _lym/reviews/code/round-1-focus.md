---
round: 1
focus:
  - "No real cargo, cargo-nextest or rustfmt has run for this change: check each assumption about their behaviour against their documented contracts, namely the `.cargo-checksum.json` with an empty file list, a directory source made of links to crate directories, crates.io replacement through the run's CARGO_HOME config, CARGO_NET_OFFLINE, the version output forms rustupVersion parses, and the `--tool-config-file` word built around `\"$LYM_RESULTS_CONFIG_FILE\"`."
  - "Trace a Rust run on the farm end to end (internal/farmserve/rust.go, languages.yaml rust farm block, internal/farmlisten/rust.go): which cargo, rustc and cargo-nextest the commands resolve to, what a rust-toolchain file or a `.cargo/config.toml` in the tree does there, and whether anything the run or the toolchain transfer needs is left out (dropped entries, carried files, system packages, linked programs)."
  - "internal/farmlisten/cargolock.go and the cargo-lock layout in internal/farmwire/dependency.go: settle which Cargo.lock shapes, crate names, versions and archive contents both ends accept or refuse, whether the two ends agree on them, and how partial, concurrent or repeated fetches, sends and cache trims leave the fetch root and the farm's crate cache."
  - "Nextest on the farm: check the results config file path from gatecli through farmwire to writeResultsConfig and the runner, including name and text validation, the placeholder substitution, older-peer handling under the protocol version bump, and every place that still assumes a nextest tier stays local or that reads the removed ResultsFileStaysLocal setting for it."
  - "Scope against the answer key's Build list: enumerate the places each other farm language's toolchain and dependency kinds are handled (provisioning, caller and farm registries, listings, cleanup, docs) and check that Rust is covered in each."
  - "Tests: check the edits to existing tests (internal/farmserve/runner_integration_linux_test.go, internal/langtable tests and literalscan enforcement, internal/farmwire tests, commit 7eea3b670) for loosened or changed meaning, and whether the new tests cover the changed paths on a machine with no cargo."
  - "Docs and package comments (docs/rust-hub.md, docs/gate-farm.md, docs/languages.md, the doc.go files, farmdoc.go, countersdoc.go): check that each claim matches the code and that they agree with each other."
---

Seed pass from the decision record, the commit list and a skim of the non-test diff. No entry states a verdict.

The record holds only a Goal section, so scope is measured against its Build list and Limit.
