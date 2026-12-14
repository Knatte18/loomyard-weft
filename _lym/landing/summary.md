# Add `lym machine setup` to report what a machine lacks

`lym machine setup` is a new verb that reports what this machine lacks for lym and its live hubs.
It runs from any directory, so a new or changed machine can be checked in one place.
It installs nothing.

Each item is one line: its state (present, missing, below floor or refused), who needs it and its fix.
The verb exits non-zero while an item is not present or a live hub's config does not load.
The items are:

- lym's own programs: git and tmux against their version floors, `cc`, `gh`,
  and `curl` when a checked program installs through a command.
- The programs of the language rows each live hub names in `gate.scoper` and `gate.farm.toolchains`.
  `--language <row>` (repeatable) adds a row's programs for a hub not on the machine yet.
- The `claude` program, the GitHub token and each registered Claude account's login.
- tenter's Landlock and `dev.tty.legacy_tiocsti` checks, when a live hub has `shuttle.tenting` on.

## Design decisions

- Every shipped row in `languages.yaml` now has a `machine` block, parsed in `internal/langtable`.
  Each program has a docs link and either an apt package, an install command with its `bin_dir`,
  or, with neither, a `requires` fact the operator judges.
  The parser refuses a malformed entry and accepts a row without the block; a test covers both,
  and another over the shipped table fails when a row lacks the block.
- `go`, `dotnet`, `node` and `npm` have no install route, since apt's versions do not serve every hub.
  Being found is enough for them to read present, whatever their version.
- A program found only in its `bin_dir` reads present, with a hint to fix `PATH`, and does not fail the exit code.
  A later command whose `PATH` lacks that directory still misses it.
- Only each hub's prime config is read.
  A beam that turns tenting on while its prime has it off adds no kernel items.
- The report lives in the new `internal/machinesetup`, with every outside read behind a seam.
  git's version is read through `gitexec.VersionLine` rather than the package's own probe runner,
  a departure from that runner that follows `PATTERN-gitrepo-client-boundary`.
- The verb's only writes are githubclient's token cache and, on a machine with no account registry,
  the registry's first-read seed.
- `githubclient.CheckToken` is new and reports whether a token resolves without returning it.
- The Debian package-name check moved from `gatecli` to `langtable.IsDebianPackageName`, which both now use.

## Tests

A table test of the report in `internal/machinesetup`, over fake seams, covers two hubs sharing programs,
a hub whose config does not load, `--language` and an unknown `--language`,
the report-only and version-floor items, and kernel items only for a hub with `shuttle.tenting` on.

## To check by hand

- Probe wait bound, `RunProbe` in `internal/machinesetup/probe.go`:
  confirm that a descendant holding the output pipe cannot stall a probe.
  `WaitDelay` bounds the read, and a probe that exited 0 counts as passed.
- The `rustfmt` probe, in `languages.yaml` and `probe.go`: running a rustup proxy can install a toolchain.
  The probe runs in `/` with `RUSTUP_AUTO_INSTALL=0`, which a rustup older than 1.28.1 ignores.
- The token item inside a tent, `CheckToken` and `tokenItem`:
  confirm that it reads refused and that a host shell is the right way forward.
- The Rust row's assumptions were not checked on a machine with rustup:
  that rustup's installer puts a `rustfmt` proxy in `.cargo/bin` whatever the profile,
  that a proxy without its component exits non-zero,
  and that `-y` passes the installer's check for an existing Rust.

## Merge danger

**Door:** two-way
**Blast radius:** langtable
