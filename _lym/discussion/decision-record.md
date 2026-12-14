## Goal

Add lym machine setup reporting what this machine lacks for lym and its hubs

Takes: D1's check and report steps: every item checked, one line per item (present, missing or below its floor) with the hubs that need it and its fix, presence by PATH or bin_dir plus the probe, the new-shell hint for a program found only in its bin_dir, the non-zero exit while any item is missing, below its floor or refused or any live hub's config does not load, --language repeatable and an unknown row refused naming the rows, the operator audience, and the only writes being githubclient's token cache and the account registry's first-read seed. D4 whole: the machine block on every shipped row as D4 lists it, the parser refusals, a row without the block accepted, the tier0 shipped-table test; the Debian package-name pattern moves from internal/gatecli/farmssh.go into internal/langtable, which farmSetupPackages then calls, since langtable is a leaf that may not import gatecli (pattern/PATTERN-language-table.md). D5 whole: live hubs from hubregistry, each prime's gate and shuttle config through configengine (machinecli's primeOfHub and hubgeom.OwnSettingDirs), the scoper row plus each gate.farm.toolchains row, an unknown toolchain name a warning, a hub whose config does not load reported and the others going on, one item per program listing every hub. D6's checks: lym's own named list (git and tmux by toolfloor.CheckGit and CheckTmux, cc, gh, curl only when a checked program has an install command), and the five report-only items through githubclient's new exported token reader, shuttleengines.AccountKeeper and tenter's LandlockABI, CheckKernel and CheckLegacyTIOCSTI. D7's runner rule for the version probes and probes this part starts: one runner in internal/machinesetup that logs spawn and end through internal/logger and waits, and every outside read a seam of the verb's deps; the machine-setup-install part carries D7 as a decision with its criterion.
Delivers: lym machine setup that reports every item and exits non-zero while one is missing, with no install yet; the machine block on every shipped language row; the shared Debian package-name check; githubclient's exported token reader; PATTERN-cli-cobra's background naming internal/machinesetup among machinecli's callees; cmd/lym's sandbox-coverage exemption for machine naming the new verb.
Exports: langtable's machine block types, Row field and Debian package-name check: called by internal/machinesetup's report in this part and by langtable's parser and gatecli's farmSetupPackages in this part. githubclient's exported token reader: called by machinecli's productionDeps in this part. internal/machinesetup's report entry and deps: called by the setup verb in internal/machinecli in this part. The setup verb under lym machine: mounted by machinecli.Command in this part.

## Scope

The part changes these packages:

- internal/langtable (about 280 changed lines)
- internal/gatecli (about 10 changed lines)
- internal/githubclient (about 40 changed lines)
- internal/machinesetup (about 900 changed lines)
- internal/machinecli (about 140 changed lines)
- cmd/lym (about 3 changed lines)
- pattern (about 4 changed lines)

## Decisions

### D1 — One verb, `lym machine setup`, that reports and then installs

`lym machine setup` checks every item, prints one line per item (present, missing or below its floor), the hubs that need it and its fix,
and then, when any item is missing or below its floor and has an install route (D3), shows the commands it would run, the apt install naming the most it may install (D3), and asks `Install? [y/N]`.
On yes it runs them, then checks every item again and prints the result.
A program is present when it is found on `PATH` or in its `bin_dir` (D4), and its entry's `probe`, when it names one, exits 0, in the first check and the re-check alike;
one found only in its `bin_dir` is reported with "open a new shell, or add `<bin_dir>` to `PATH`".
Bound: such a program holds no exit non-zero, so a hub's gate calls whose `PATH` lacks that directory still miss it; the hint is the way forward.
It exits non-zero while any item it checks is missing, below its floor or refused, the report-only items of D6 included,
and while any live hub's config does not load (D5):
an operator who will not meet a kernel item turns `shuttle.tenting` off for that hub.
Flag `--language <row>`, repeatable, adds a row's programs for a machine that holds no hub of that language yet, such as before its first `lym fabric clone`;
a name that is no row is refused, naming the rows.
The verb carries the operator audience, which labels the index and refuses no caller (`internal/clihelp/annotations.go`), and writes no tracked record and no config.
Its only writes besides the installs are githubclient's token cache (D6) and, on a machine with no account registry record,
the one-time seed of the machine-wide Claude account registry that its first read writes.

Rationale: one verb with one confirm keeps a new machine to a single step, and `lym machine` is already the machine-wide group that works from any directory.

### D4 — Every shipped language row carries a `machine` block naming its programs

`internal/langtable/languages.yaml` gains a `machine` block on every row: a list of programs, each with its `name`, a `docs` link,
and at most one of an `apt` package or an `install` command; an `install` entry also names the `bin_dir` under the user's home where its installer puts the program.
An entry with no route names `requires`, the hub fact its program must meet, which the item's line prints beside its docs link whether the program is present or missing.
An entry may name a `probe`, arguments the runner runs the found program with; a found program whose probe exits non-zero reads missing.
The probe runs the copy in the entry's `bin_dir` when one is there, else the one on `PATH`, since the later commands' `PATH` puts the `bin_dir` first.
A row that needs no program, such as `none`, carries an empty list.
The parser refuses an entry with both routes, one without `docs`, an `install` entry without `bin_dir`, an entry with no route and no `requires`,
and an `apt` value that fails the Debian package-name pattern the farm setup checks.
The parser accepts a row without the block, so hand-written test tables keep parsing;
a tier0 test over the shipped table fails when a shipped row lacks it, so a row added later states its programs.
The farm block's `programs` and `system_packages` stay as they are: the farm names what a farm run executes and what a farm machine installs,
the machine block what this machine installs.

Each shipped row's block:

- go: `go` with no route, only its docs and `requires`: apt's `golang-go` is older than the Go a hub's `go.mod` asks, and the gate runs Go with `GOTOOLCHAIN=local`.
- none: an empty list.
- dotnet: `dotnet` with no route, only its docs (Microsoft's .NET install page for Ubuntu) and `requires`:
  the SDK a hub runs is the one the worktree's `global.json` names (`internal/farmlisten/provision.go:63`),
  so apt's `dotnet-sdk-8.0` serves only a hub that pins 8.0.
  The farm block's `system_packages`, `libunwind8` and `libicu-dev`, stay a farm machine's list; the machine block names no library,
  since an item is a program looked up on `PATH`, and the .NET install page names the libraries the SDK needs.
- python: `uv` alone, through `curl -LsSf https://astral.sh/uv/install.sh | sh`, `bin_dir` `.local/bin`.
  The block names no `python3`: the hub's interpreter must be a CPython that `uv python install` installed (`docs/python-hub.md`),
  which is no program on `PATH` and stays the hub's own setup step there.
- typescript: `node` and `npm` with no route, only the Node.js download page's link (the nodejs.org tarball, nvm or fnm) and `requires`:
  a system node under `/usr` is no toolchain a farm can be sent (`docs/typescript-hub.md`),
  and noble's `nodejs` is 18, whose security support has ended.
- rust: `rustup` through `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile default`,
  `rustfmt` through `rustup component add rustfmt`, so a toolchain installed earlier with a profile that lacks it gains it,
  and `cargo-nextest` through `cargo install --locked cargo-nextest`, in that table order, each with `bin_dir` `.cargo/bin`.
  The row names `rustup`, not `cargo`: noble's apt `cargo` on `PATH` would read present and keep rustup-init from running.
  The `rustfmt` entry names the probe `--version`, since rustup-init puts a `rustfmt` proxy in `.cargo/bin` whatever the profile.
  `cargo-nextest`'s docs link is its from-source install page, which names the Rust it needs.

Bound: a table entry with no route is judged present when its program is on `PATH`, which does not judge its version or kind.
Its `requires` line names the fact the verb leaves to the operator:
for `go`, the Go release the hub's `go.mod` names, run under `GOTOOLCHAIN=local`;
for `dotnet`, the SDK the worktree's `global.json` names;
for `node` and `npm`, an official Node.js distribution, not a node under `/usr` or `/usr/local`.

Rationale: `PATTERN-language-table` keeps every language fact in the one table, and the farm block does not fit, since the Rust row has none.

### D5 — The hubs read are the live hubs of `internal/hubregistry`, through each hub's prime config

For each hub `hubregistry` lists as live, the verb resolves the hub's prime worktree from the hub path, builds the config dirs of that prime as absolute paths,
and loads its gate and shuttle config through `configengine`, as `PATTERN-cwd-resolution` asks of engines.
It takes the row `gate.scoper` names plus each row `gate.farm.toolchains` names, which the gate template says a tier run needs on `PATH` (`internal/gateslot/template.yaml`).
A `gate.farm.toolchains` name that is no row of the shipped table is a warning naming the hub and the name, and the hub's other items go on.
A hub whose config does not load is reported with its load error as the way forward, saying that hub's programs and kernel items went unchecked;
the other hubs go on, and the verb exits non-zero (D1).
A program needed by several hubs is one item listing every hub.

Bound: only the prime's resolved config is read, so a beam whose own layer turns on `shuttle.tenting` while the prime's is off adds no kernel items.

Rationale: the hub's own row choice is the only source `PATTERN-language-table` allows, and the registry is how machine-wide verbs find hubs.

### D6 — lym's own needs and the report-only items

lym's own items are one named list in `internal/machinesetup` (new): git and tmux, judged by `toolfloor.CheckGit` and `toolfloor.CheckTmux` on their version lines;
a C compiler (`cc`, apt `build-essential`); `gh` (apt `gh`);
`curl` (apt `curl`), the downloader the shipped install commands use, an item only when a program the run checks has an `install` command.
Each carries a docs link, as a table entry does.
These install through D3's apt route, which runs before the command route.

Five kinds of item are reported only, never installed:

- the `claude` program, with Claude Code's install page as its docs link.
- the GitHub token, read through a new exported reader in `internal/githubclient`; a missing one names `gh auth login` or `GH_TOKEN`.
  The read may run `gh auth token` for up to its five seconds and write githubclient's token cache.
- the Claude accounts the machine-wide registry holds, read through `shuttleengines.AccountKeeper` as `registeredAccountNumbers` in `internal/machinecli/cli.go` does,
  each judged by its `RegisteredAccount.LoggedIn`;
  an account without a login names `lym claude login <n>`.
  An empty registry, as `RegisteredAccounts` returns on a machine with no `~/.claude-account<n>` directory,
  is a missing item naming `lym claude account register <n>` and then `lym claude login <n>`.
- the kernel's Landlock ABI, judged by tenter's `LandlockABI` and `CheckKernel`, when a live hub has `shuttle.tenting` on.
- the kernel's `dev.tty.legacy_tiocsti` setting, judged by tenter's `CheckLegacyTIOCSTI` under the same condition.

A refusal is reported with the way forward its owner names.

Rationale: `PATTERN-github-auth` puts every token read in `internal/githubclient`, `PATTERN-shuttle-provider-seam` puts Claude specifics under its engine,
and tenter judges its own kernel needs, so the verb asks each owner instead of repeating its rule.

## Constraints

- Ubuntu 24.04 (noble) archive versions the apt route rests on: `git` 2.43 and `gh` 2.45, per packages.ubuntu.com/noble/git and /gh (2026-12-14),
  and `tmux` 3.4: `internal/toolfloor/doc.go` states GitFloor 2.43.0 and TmuxFloor 3.4 are the versions Ubuntu 24.04 ships.
  `build-essential`'s and `curl`'s versions are nothing the verb rests on.
- The gate runs Go with `GOTOOLCHAIN=local` (`internal/gocmdenv/doc.go`), so a Go toolchain older than a hub's `go.mod` fails the gate; noble's `golang-go` is 1.22, which is why D4 gives Go no route.
- noble's `dotnet-sdk-8.0` is 8.0.133 (packages.ubuntu.com/noble/dotnet-sdk-8.0, 2026-12-14).
- noble's `nodejs` is 18.19.1 and `npm` 9.2.0, two packages in universe (packages.ubuntu.com/noble/nodejs and /npm, 2026-12-14);
  Node.js 18's security support ended on 30 April 2025 (endoflife.date/nodejs).
- noble's `rustc` and `cargo` are 1.75 (packages.ubuntu.com/noble/rustc and /cargo, 2026-12-14),
  and cargo-nextest builds only with Rust 1.91 or later and with `--locked` (nexte.st/docs/installation/from-source/, 2026-12-14),
  so apt's cargo cannot install it.
- rustup's installer puts its programs in `$HOME/.cargo/bin`, which `CARGO_HOME` moves; its `default` profile carries rustfmt and clippy on top of rustc, rust-std and cargo,
  and its installation page passes `-y` in its scripted example (rust-lang.github.io/rustup, installation and concepts/profiles pages, 2026-12-14).
  Not checked on a machine with rustup (none here, 2026-12-14): that rustup-init writes a proxy for each tool, `rustfmt` among them, into that directory whatever the profile,
  that a proxy whose component is not installed exits non-zero, and that `-y` passes rustup-init's check for an existing Rust such as apt's under `/usr/bin`.
- uv's installer puts uv in the user executable directory: `$XDG_BIN_HOME`, else `$XDG_DATA_HOME/../bin`, else `$HOME/.local/bin`;
  `UV_INSTALL_DIR` moves it, and it may edit shell profiles unless `UV_NO_MODIFY_PATH` is set
  (docs.astral.sh/uv/reference/installer/ and /storage/, 2026-12-14).
  An installer's profile edits never change the `PATH` of the process that started it.
- apt's configure-index lists `dpkg::lock::timeout`, but neither noble man page, apt-get(8) nor apt.conf(5), says which lock it covers.
  The verb rests on no wait: a lock still held fails the apt step, which D3 handles as any failed apt step.
- tenter v0.5.0 exports `LandlockABI`, `CheckKernel` (refuses a kernel without Landlock or below ABI 9, naming Linux 7.1) and `CheckLegacyTIOCSTI` in its `tenter` package, which lym already imports.
- No row's program or package name is spelled in Go outside the table; lym's own list and the prompt's answer words are named constants (`PATTERN-code-conventions`).
- `internal/machinecli` stays not standalone-capable, the verb mounted in its existing subtree (`PATTERN-cli-cobra`).
- Acting on the survey's gap 5 updates the survey's preamble and its index entry (`PATTERN-research-preamble`).

## Auto-mode assumptions

D1 to D7 are auto-picks; the support log's question ledger records each with its reason.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - probe-wait-unbounded-by-descendant-pipe (class design, severity MEDIUM, open in rounds 1)
  - rustfmt-probe-may-install-toolchain (class design, severity MEDIUM, open in rounds 1)
  - token-item-wrong-way-forward-in-tent (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1, D5: one tier0 table test of the report in `internal/machinesetup` (new) with fake deps covers two live hubs whose rows need overlapping programs (each program once, listing every hub),
  a hub whose config does not load (its load error as the way forward, a warning naming what went unchecked, the other hub's items still present, and a non-zero exit),
  `--language` adding a row's programs, and an unknown `--language` refused naming the rows.
- D4: one tier0 test in `internal/langtable` refuses each malformed `machine` entry (both routes, no `docs`, `install` without `bin_dir`, no route and no `requires`, a bad `apt` name)
  and accepts a row without the block;
  a tier0 test over the shipped table fails when a shipped row lacks the block.
- D6: within the report test, git or tmux below its floor shows its floor version, a missing token names `gh auth login`, an account without a login names the login verb for it,
  an empty account registry names `lym claude account register <n>`, a missing `claude` program shows its docs link,
  a present no-route program's line carries its docs link and its `requires` fact,
  and the kernel items appear only when a live hub has `shuttle.tenting` on.
