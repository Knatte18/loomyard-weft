# Run a Rust hub's tier runs on the gate farm

A paired gate farm now takes a Rust hub's tier runs, as it does for the other language rows with a farm block.
Until now the `rust` row had no farm block, so its runs stayed on the caller's machine,
and a `nextest` tier stayed local on any hub.

- The `rust` row of `internal/langtable/languages.yaml` gets a farm block,
  with a `rustup` toolchain kind and a `cargo-lock` dependency kind on both ends.
- A `nextest` tier with one invocation can run on the farm.
- The farm protocol version goes from 13 to 14.
  A farm that speaks another version gets no lease until it has taken the hub's `lymfarm`,
  which it does by itself once its active runs end, so no farm-side step is needed.
- `docs/rust-hub.md`, `docs/gate-farm.md` and `docs/languages.md` describe the Rust farm support
  and the `nextest` routing.

## Design decisions

- **Toolchain.** It is the sysroot `rustc --print sysroot` names in the anchor worktree,
  so a `rust-toolchain.toml` there picks it.
  It travels without `share` and `lib/rustlib/src`, with the caller's `cargo-nextest` in its `bin`.
  The version combines both, such as `1.83.0+nextest0.9.85`, so upgrading either one provisions the farm again.
  A system rustc under `/usr` or `/usr/local` keeps runs local.
- **Crates.** The caller fetches each crate the farm lacks from crates.io, checks it against the lock's SHA-256,
  unpacks it and sends it unpacked.
  The `.cargo-checksum.json` written for it has an empty file list, so cargo checks only the package checksum.
- **What stays local.** A worktree with no readable `Cargo.lock`, a package from git or another registry,
  or a crates.io package with no checksum.
- **Per-run directory source.** Each run gets its own `CARGO_HOME` that replaces crates.io with links
  to the crates its lease names that the farm holds whole.
  A crate still being received is left out, since cargo loads every manifest in a directory source.
  To support this, the runner's input now carries the lease's dependencies.
- **nextest config.** cargo-nextest takes the JUnit path only from a config file.
  The run request carries that file's text with a `{junit_file}` placeholder,
  and the farm writes it and names it in `LYM_RESULTS_CONFIG_FILE`.
- **Known bound.** A worktree's own `.cargo/config.toml` outranks the run's cargo home,
  so one that replaces crates.io itself wins on the farm.

## Check by hand

No real `cargo`, `rustc` or `cargo-nextest` has run against this change. With a Rust hub and a paired farm, check that:

- the toolchain provisions and runs from its copied directory;
- cargo builds offline from the unpacked crates and accepts the checksum files;
- the installed cargo-nextest writes its JUnit file through the farm-written config, and the file comes back;
- `gcc` and `libc6-dev`, added by the farm setup script, are enough to link the test binaries.

## Merge danger

**Door:** two-way
**Blast radius:** farm
