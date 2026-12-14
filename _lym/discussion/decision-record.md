# Decision record — machine-setup-helper

## Goal

Add `lym machine setup`, a verb that finds what this machine lacks for lym and for the hubs it holds, and installs what it can after the operator agrees at a terminal.
The operator asked for installs, not a check alone (entry, 2026-12-14).
This closes gap 5 of `docs/research/harness-gap-survey.md`.

## Scope

In:

- A new verb `setup` in the `lym machine` group (`internal/machinecli`), backed by a new package `internal/machinesetup` (new).
- lym's own needs: git and tmux at the floors of `internal/toolfloor`, a C compiler, `gh`, a GitHub token, a logged-in Claude account for each account the machine registers.
- Each live hub's language needs, read from a new `machine` block in every row of `internal/langtable/languages.yaml`.
- tenter's kernel needs, reported when a live hub has `shuttle.tenting` on.
- `docs/getting-started.md` names the verb, and the survey's preamble and index entry record that gap 5 is acted on.

Out:

- Building or installing lym itself, and installing Go: the verb runs from a lym built on this machine, so Go and a C toolchain are there already.
- Any package manager but apt; release binaries; a farm machine, which keeps its setup script in `internal/gatecli/farmssh.go`.
- Running a login, changing the kernel or a sysctl (D6).
- `gate.farm.packages`, which names packages for a farm machine, not this one.

## Decisions

### D1 — One verb, `lym machine setup`, that reports and then installs

`lym machine setup` checks every item, prints one line per item (present, missing or below its floor), the hubs that need it and its fix,
and then, when any item is missing or below its floor and has an install route (D3), shows the exact commands it would run and asks `Install? [y/N]`.
On yes it runs them, then checks every item again and prints the result.
It exits non-zero while any item it checks is missing, below its floor or refused, the report-only items of D6 included:
an operator who will not meet a kernel item turns `shuttle.tenting` off for that hub.
Flag `--language <row>`, repeatable, adds a row's programs for a machine that holds no hub of that language yet, such as before its first `lym fabric clone`;
a name that is no row is refused, naming the rows.
The verb carries the operator audience, which labels the index and refuses no caller (`internal/clihelp/annotations.go`), and writes no tracked record and no config.

Rationale: one verb with one confirm keeps a new machine to a single step, and `lym machine` is already the machine-wide group that works from any directory.

### D2 — Installing needs a terminal and the operator's yes; nothing else unlocks it

The verb installs only when both stdin and stdout are a terminal and the operator answers `y` or `yes` at its prompt.
No flag skips the prompt.
Without a terminal it reports, prints the commands it would run and installs nothing, so an agent or the orch can run it to diagnose and tell the operator to run it in a terminal.

Bound: the verb installs only what the shipped table and lym's own list in `internal/machinesetup` (new) name, never a command from hub config or any other input; `--language` only selects rows.
An agent's Bash tool call has no terminal: `test -t 0` and `test -t 1` both answered not a terminal in this session's Bash tool (2026-12-14),
and the shell guard refuses the raw `tmux` and `script` commands that would give it one.
The installers run with the terminal attached, so `sudo` asks for its own password.

Rationale: installing system packages is an operator act; a terminal with a typed yes keeps agents out without a new guard row.

### D3 — Two install routes: apt for packages, a row's shipped command for the rest

The apt route: the verb asks apt for each missing package's install candidate, then runs one `sudo apt-get update`
and one `sudo apt-get install -y --no-install-recommends -o DPkg::Lock::Timeout=120 <packages>` for every package with a candidate.
A package without a candidate is reported with its name and docs link, so one unknown package never sinks the batch.
A program present but below its floor (git, tmux) joins the apt list the same way, and the re-check judges the floor again.
On a machine without `apt-get`, apt items are reported with their package name and not installed.

The command route: a program whose `machine` entry names an `install` command runs it as the operator's user, without `sudo`, shown verbatim before the prompt.
Commands run in table order, each with `PATH` extended by the `bin_dir` of every program installed before it, so rustup's `cargo` serves a later `cargo-nextest` install.

A failed apt step marks the apt items failed and the command route still runs; a failed install command marks its program failed and the next command runs.
The result names each failing command.
After the install the verb looks each program up on `PATH`, then in its `bin_dir`;
one found only in its `bin_dir` counts as present and is reported with "open a new shell, or add `<bin_dir>` to `PATH`".

Rationale: apt covers lym's own tools and most rows on the Ubuntu 24.04 baseline `internal/toolfloor` sets;
uv and Rust ship user-level installers apt does not replace, and those installers put their programs in a home directory a running process's `PATH` lacks.

### D4 — Every shipped language row carries a `machine` block naming its programs

`internal/langtable/languages.yaml` gains a `machine` block on every row: a list of programs, each with its `name`, a `docs` link,
and at most one of an `apt` package or an `install` command; an `install` entry also names the `bin_dir` under the user's home where its installer puts the program.
A row that needs no program, such as `none`, carries an empty list.
The Go row's `go` entry names no route, only its docs: apt's `golang-go` is older than the Go a hub's `go.mod` asks, and the gate runs Go with `GOTOOLCHAIN=local`.
The parser refuses an entry with both routes, one without `docs`, an `install` entry without `bin_dir`, and an `apt` value that fails the Debian package-name pattern the farm setup checks.
The parser accepts a row without the block, so hand-written test tables keep parsing;
a tier0 test over the shipped table fails when a shipped row lacks it, so a row added later states its programs.
The farm block's `programs` stay as they are: the farm names what a farm run executes, the machine block what this machine installs.
The Rust row's block names `cargo` and `rustfmt` through rustup's installer and `cargo-nextest` through its install, after `cargo` in table order.

Rationale: `PATTERN-language-table` keeps every language fact in the one table, and the farm block does not fit, since the Rust row has none.

### D5 — The hubs read are the live hubs of `internal/hubregistry`, through each hub's prime config

For each hub `hubregistry` lists as live, the verb resolves the hub's prime worktree from the hub path, builds the config dirs of that prime as absolute paths,
and loads its gate and shuttle config through `configengine`, as `PATTERN-cwd-resolution` asks of engines.
It takes the row `gate.scoper` names plus each row `gate.farm.toolchains` names, which the gate template says a tier run needs on `PATH` (`internal/gateslot/template.yaml`).
A hub whose config does not load is a warning saying that hub's programs and kernel items went unchecked, and the other hubs go on.
A program needed by several hubs is one item listing every hub.

Bound: only the prime's resolved config is read, so a beam whose own layer turns on `shuttle.tenting` while the prime's is off adds no kernel items.

Rationale: the hub's own row choice is the only source `PATTERN-language-table` allows, and the registry is how machine-wide verbs find hubs.

### D6 — lym's own needs and the report-only items

lym's own items are one named list in `internal/machinesetup` (new): git and tmux, judged by `toolfloor.CheckGit` and `toolfloor.CheckTmux` on their version lines;
a C compiler (`cc`, apt `build-essential`); `gh` (apt `gh`).
These install through D3's apt route.

Four kinds of item are reported only, never installed:

- the GitHub token, read through a new exported reader in `internal/githubclient`; a missing one names `gh auth login` or `GH_TOKEN`.
  The read may run `gh auth token` for up to its five seconds and write githubclient's token cache.
- each Claude account the machine-wide registry holds, checked by a new login-status member of the Claude engine under `internal/shuttleengine/claudeengine`, reached through the shuttle engine seam;
  a missing login names lym's Claude login verb for that account.
- the kernel's Landlock ABI, judged by tenter's `LandlockABI` and `CheckKernel`, when a live hub has `shuttle.tenting` on.
- the kernel's `dev.tty.legacy_tiocsti` setting, judged by tenter's `CheckLegacyTIOCSTI` under the same condition.

A refusal is reported with the way forward its owner names.

Rationale: `PATTERN-github-auth` puts every token read in `internal/githubclient`, `PATTERN-shuttle-provider-seam` puts Claude specifics under its engine,
and tenter judges its own kernel needs, so the verb asks each owner instead of repeating its rule.

### D7 — Every outside effect goes through the verb's deps

Each version probe, `apt-get` call and install command starts through one runner in `internal/machinesetup` (new) that logs the spawn and its end through `internal/logger` and waits on the process.
The runner, the terminal test and prompt, the `PATH` lookup, the hub reads, and the token, login and kernel judges of D6 are seams of the verb's deps,
so tests start no real process and read no real token, account or kernel.

Rationale: `PATTERN-child-processes` asks the logged, waited spawn, and `internal/machinecli`'s doc asks every verb's outside effects behind its deps.

## Constraints

- Ubuntu 24.04 (noble) archive versions the apt route rests on, per packages.ubuntu.com for noble: `git` 2.43, `tmux` 3.4, `build-essential`, `gh` 2.45, `python3` 3.12, `nodejs` 18 with `npm`, `dotnet-sdk-8.0`.
  `internal/toolfloor` sets its git and tmux floors at these versions.
- The gate runs Go with `GOTOOLCHAIN=local` (`internal/gocmdenv/doc.go`), so a Go toolchain older than a hub's `go.mod` fails the gate; noble's `golang-go` is 1.22, which is why D4 gives Go no route.
- uv and Rust ship no apt package at a usable version on noble; their vendors' installers, uv's `https://astral.sh/uv/install.sh` and rustup's `https://sh.rustup.rs`, install under the user's home (`~/.local/bin` and `~/.cargo/bin`) and change only shell profiles, not a running process's `PATH`.
- tenter v0.5.0 exports `LandlockABI`, `CheckKernel` (refuses a kernel without Landlock or below ABI 9, naming Linux 7.1) and `CheckLegacyTIOCSTI` in its `tenter` package, which lym already imports.
- No row's program or package name is spelled in Go outside the table; lym's own list and the prompt's answer words are named constants (`PATTERN-code-conventions`).
- `internal/machinecli` stays not standalone-capable, the verb mounted in its existing subtree (`PATTERN-cli-cobra`).
- Acting on the survey's gap 5 updates the survey's preamble and its index entry (`PATTERN-research-preamble`).

## Auto-mode assumptions

D1 to D7 are auto-picks; the support log's question ledger records each with its reason.

## Open risks

- `lang-rust-row` edits `internal/langtable/languages.yaml` and is at Code review; it will likely land first, and this run then adds the Rust row's block (D4).
  If it lands second, its row gains the block when it merges, and the shipped-table test catches a miss at tier0.
- A vendor installer's URL or behaviour can change upstream; the row's `docs` link is the fallback the report names.

## Acceptance criteria

- D1, D5: one tier0 table test of the report in `internal/machinesetup` (new) with fake deps covers two live hubs whose rows need overlapping programs (each program once, listing every hub),
  a hub whose config does not load (a warning naming what went unchecked, the other hub's items still present), `--language` adding a row's programs, and an unknown `--language` refused naming the rows.
- D1, D2, D3, D7: one tier0 table test of the install flow with a fake runner and terminal covers:
  no terminal (no install command started, the commands printed, non-zero exit while an item is missing);
  answer `n` or empty (no install command);
  answer `y` (apt candidate query, `sudo apt-get update`, one `sudo apt-get install` naming every missing package with a candidate, then each install command in table order with `PATH` extended by earlier `bin_dir`s, then the re-check);
  a package without a candidate reported and left out of the install;
  a failed apt step with the command route still running, and the result naming the failing command;
  a program found only in its `bin_dir` after install counted present with the new-shell hint;
  git below its floor joining the apt list;
  no `apt-get` on the machine, apt items reported only.
- D4: one tier0 test in `internal/langtable` refuses each malformed `machine` entry (both routes, no `docs`, `install` without `bin_dir`, a bad `apt` name) and accepts a row without the block;
  a tier0 test over the shipped table fails when a shipped row lacks the block.
- D6: within the report test, git or tmux below its floor shows its floor version, a missing token names `gh auth login`, an account without a login names the login verb for it, and the kernel items appear only when a live hub has `shuttle.tenting` on.
- Review: `docs/getting-started.md` tells the operator to run `lym machine setup` in a terminal after building lym and again after `lym fabric clone`.
- Review: the survey's preamble and its index entry in `docs/research/README.md` record that gap 5 is acted on by this change.
- Review: the `internal/machinecli` package doc names the `setup` verb and its terminal gate.

## Notes for the plan writer

- `farmSetupPackages` in `internal/gatecli/farmssh.go` already validates Debian package names; share the pattern rather than copy it.
- `PATTERN-cli-cobra`'s background lists the packages `internal/machinecli` calls; add `internal/machinesetup` (new) there.
