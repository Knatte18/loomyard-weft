# Add lym machine setup, reporting what this machine lacks for lym

`lym machine setup` checks every program, credential and kernel setting that lym and the live hubs of the machine record need on this machine.
It prints one line per item: present, missing, below its floor or refused, the hubs that need it, and its fix.
It exits non-zero while any item is missing, below its floor or refused, or while a live hub's config does not load.
It installs nothing yet.

## What it checks

- **lym's own programs**, one named list in `internal/machinesetup`: git and tmux, judged by `toolfloor.CheckGit` and `CheckTmux` on their version lines, so a version below the floor shows the floor;
  `cc` (apt `build-essential`); `gh`; and `curl`, but only while a checked program installs through a command.
- **Each live hub's programs**: the machine block of the row its `gate.scoper` names and of each row its `gate.farm.toolchains` names, read from the gate config of the hub's prime.
  A program several hubs need is one item that lists every hub.
  A farm toolchain that is no row is a warning naming the hub and the name.
  A hub whose config does not load is reported with its load error as the way forward, its programs and kernel items go unchecked, the other hubs go on, and the verb exits non-zero.
- **`--language <row>`**, repeatable, adds a row's programs for a hub not on the machine yet; a name that is no row is refused, naming the rows.
- **Report-only items**: the `claude` program with Claude Code's install page; the GitHub token, missing ones naming `gh auth login` or `GH_TOKEN`;
  each Claude account the machine-wide registry holds, judged by its login, with an empty registry naming `lym claude account register 1` then `lym claude login 1`;
  and, only while a live hub's shuttle config turns tenting on, tenter's `CheckKernel` on the Landlock ABI and `CheckLegacyTIOCSTI` on `/proc/sys/dev/tty/legacy_tiocsti`, each refusal carrying tenter's way forward.

A program is present when it is found on `PATH` or in its `bin_dir` under the home directory, and its probe, when it names one, exits 0.
The probe runs the `bin_dir` copy when one is there, since the install commands put that directory first.
A program found only in its `bin_dir` is present, with the fix "open a new shell, or add `<bin_dir>` to PATH", and does not make the verb exit non-zero.

## The language table's machine block

Every shipped row in `internal/langtable/languages.yaml` gains a `machine` block: each program's `name`, `docs` link, and at most one route, an `apt` package or an `install` command with its `bin_dir`.
A program with no route names `requires`, the hub fact it must meet; its line prints that fact and the docs link whether the program is present or not.
An optional `probe` gives the arguments a found program is run with.

- `go`, `dotnet`, `node` and `npm` have no route: apt's versions are older than what a hub's `go.mod`, `global.json` or farm send needs.
- `python` names `uv` alone, through its install script into `.local/bin`; the hub's CPython is one `uv python install` installs, which no `PATH` holds.
- `rust` names `rustup`, `rustfmt` (probed with `--version`, since rustup's installer leaves a proxy whatever the profile) and `cargo-nextest`, each into `.cargo/bin`.
  It names `rustup` rather than `cargo`, so apt's `cargo` on `PATH` does not read present.
- `none` has an empty list.

The parser refuses a program with both routes, one without `docs`, an `install` without `bin_dir`, one with no route and no `requires`, and an `apt` value that is no Debian package name.
It accepts a row without the block, so hand-written test tables stay short; a tier0 test fails while a shipped row lacks it.
The Debian package-name pattern moves from `internal/gatecli/farmssh.go` into `langtable.IsDebianPackageName`, which the farm setup's two package checks now call, since `langtable` may not import `gatecli`.

## Design decisions

- `internal/machinesetup` (new) builds the report; every outside read is a field of its `Deps`, so the tests hand in a machine of their own.
  `HostDeps` fills the seams that read this host, and `machinecli` adds the live hubs, the hub config loads, the token check and the accounts.
- `machinecli` loads each hub's needs from its prime's own config dirs (`primeOfHub` and `hubgeom.OwnSettingDirs`) through `gateslot.LoadConfig` and `shuttleengine.LoadConfig`.
  Only the prime's resolved config is read, so a beam whose own layer turns tenting on while the prime's is off adds no kernel items.
- `RunProbe` is the one runner of the programs a check starts: it logs the spawn and the end through `internal/logger`, waits, gives the program no input and kills it after ten seconds.
  git's version line comes from `gitexec.VersionLine` instead, since running git outside `gitexec` breaks the git client boundary.
- `githubclient.CheckToken` (new) runs the token resolution chain alone, so the token stays inside `githubclient`.
  It may run `gh auth token` for up to five seconds and write the token cache; inside a tent it resolves nothing and names a host shell.
- The verb's only writes are that token cache and, on a machine with no account registry, the seed its first read writes.
- The harness gap survey's preamble and index entry record that gap 5's check landed, report-only.
- The verb's sandbox-coverage exemption under `machine` now names `setup`, and `PATTERN-cli-cobra`'s background lists `machinesetup` among `machinecli`'s callees.

## Bounds

- A program with no route reads present when it is found on `PATH`, whatever its version or kind; its `requires` fact is the operator's to judge.
- A program found only in its `bin_dir` is still missing from the `PATH` of a hub's gate calls that lack that directory; the new-shell hint is the way forward.

## Tests

- `internal/machinesetup`: one tier0 table test of the report over a hand-parsed table and a fake machine, covering two hubs that share a program, a hub whose config does not load, an unknown farm toolchain, `--language` adding a row and `curl`, a failing probe, an unknown `--language`, git and tmux below their floors, a missing `claude`, a missing token, an account without a login, an empty registry, a present no-route program's docs and `requires`, and the kernel items with and without a tented hub.
- `internal/langtable`: each malformed machine entry as a row of the parser's refusal test, and a shipped-table test that pins every row's block.
- `internal/machinecli`: the verb's `--language` flag and its exit code through the command.

## Merge danger

**Door:** two-way
**Blast radius:** langtable
