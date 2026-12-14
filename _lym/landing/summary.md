# Run Rust gate tiers on the farm

The `rust` row of the language table had no farm block, so a Rust hub's tier runs stayed on the calling machine.
A `nextest` tier stayed local on every hub, since no farm run read the tool config file that names its JUnit file.
This change lets the farm install a Rust hub's toolchain, receive its crates and run its tiers, as it does for Go and .NET.

## nextest tiers on the farm

cargo-nextest takes its JUnit file's path from a profile in a tool config file, never from an option.
The gate wrote that file on the calling machine, beside its own JUnit file.

- `farmwire.RunRequest` gains `ResultsConfig`, a config file (name and text) the farm writes beside the run's JUnit file before the first command.
  Each `farmwire.JUnitFilePlaceholder` in the text becomes the farm's JUnit path, and `LYM_RESULTS_CONFIG_FILE` names the written file.
  A name that is no plain base name, or is the JUnit file's own, refuses the run.
- The gate's counter kinds gain an optional `farmResults`.
  The nextest kind's farm words are `--tool-config-file=lym:"$LYM_RESULTS_CONFIG_FILE" --profile=lym-gate`,
  and its request carries the same `[profile.lym-gate.junit]` config the local run writes, with the placeholder as its path.
- `langtable`'s nextest declaration drops `ResultsFileStaysLocal`, so the placement no longer bars it.
  A nextest tier with more than one invocation still stays local, as pytest and vitest do.
- `farmwire.ProtocolVersion` goes from 13 to 14, since an older farm would drop the new field and the run would write no JUnit file.

## The rustup toolchain kind

- The hub reads the sysroot `rustc --print sysroot` prints in the worktree, so rustup's proxy honours a `rust-toolchain.toml` there.
  A sysroot under `/usr` or `/usr/local`, or one lacking `bin/rustc`, `bin/cargo` or `lib/rustlib`, keeps the tier local.
  The way forward names rustup and `cargo install --locked cargo-nextest`.
- The toolchain directory travels without `share` (documentation) and `lib/rustlib/src`.
  The `cargo-nextest` on PATH travels into its `bin`, as uv does for a CPython install.
- The version is rustc's release with `+nextest` and cargo-nextest's version appended, such as `1.83.0+nextest0.9.85`.
  A pre-release adds its commit date, `1.85.0-nightly.2024-12-18+nextest0.9.85`, since one nightly name covers many builds.
- On the farm the kind keeps no cache and sets nothing; the row's program path is `bin/rustc`, so the run's PATH holds cargo and cargo-nextest.
- The row names `gcc` and `libc6-dev` as system packages, since rustc links test binaries with the system's `cc`.

## The cargo-lock dependency kind

- The hub reads `Cargo.lock`'s packages.
  A package with no source (a workspace member or path dependency) travels with the tree.
  A package from crates.io's git or sparse index is a dependency.
  Any other source, or a crates.io package with no SHA-256 checksum, keeps the tier local with the cause.
- A crate the farm lacks is fetched from `https://static.crates.io/crates/<name>/<name>-<version>.crate`, checked against the lock's checksum,
  and unpacked in the hub's fetch root as `cargo-lock/crates/<name>-<version>/`.
  A `.cargo-checksum.json` of `{"files":{},"package":"<checksum>"}` is written into it,
  and the directory is renamed into place whole.
  Only directories and regular files of the archive are unpacked, and an entry outside `<name>-<version>/` fails the fetch.
- The farm keeps the crates in `deps/cargo-lock`, laid out as a cargo directory source.
  The checksum file is the crate's marker, sent last; a crate's directory is one trim item, and its modification time records its last use.
- Before a run's first command, the kind links each crate whose checksum file is in place into a directory source in the run's temp directory.
  It writes a cargo home there whose `config.toml` replaces `crates-io` with that source, and sets `CARGO_HOME`.
  The row's `run_settings` set `CARGO_NET_OFFLINE=true`.

## Design decisions

- **The farm writes the nextest config from the request, not a counter-specific rule of its own.**
  The farm stays free of counter kinds: it writes a named file with one placeholder.
- **Crates travel unpacked, not as `.crate` archives.**
  A cargo directory source needs neither an index nor network, which a farm run has none of.
  Unpacking on the hub keeps the farm's receive path the same file copy every kind uses.
- **Each run gets its own directory source of links.**
  cargo reads every crate directory of a directory source at start;
  linking only crates whose checksum file is present keeps a crate the farm is still receiving out of a run.
- **The empty `files` map in `.cargo-checksum.json`.**
  cargo then checks the archive's checksum against the lock and checks no file one by one.

## To check by hand

- No real `cargo`, `rustc`, `rustup` or `cargo-nextest` ran against this change, on the hub or on a farm.
  The tests use laid-out fixtures and a crate archive built in the test.
- These rest on the tools' documented behaviour and want a real farm run of a Rust hub:
  cargo accepting a directory source whose `.cargo-checksum.json` has an empty `files` map;
  cargo-nextest reading a tool config file named `nextest-tool.toml` through `--tool-config-file`;
  `cargo-nextest nextest --version` printing `cargo-nextest <version> ...` when run as itself;
  and a rustup toolchain directory running on the farm machine with only `gcc` and `libc6-dev` added.
- Bound: a worktree's own `.cargo/config.toml` outranks the run's cargo home, so one that replaces crates.io itself wins on the farm.
- A crate with a build script that fetches from the network fails on the farm, which reaches no network.

## Merge danger

**Door:** two-way
**Blast radius:** farm
