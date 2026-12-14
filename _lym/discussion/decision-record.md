## Goal

Let lym machine setup install what is missing after a yes at a terminal

Takes: machine-setup-report's verb, report, items, runner and deps. D1's install steps: when any item is missing or below its floor and has an install route, show the commands and the apt install naming the most it may install, ask Install? [y/N], run them on yes, then check every item again and print the result. D2 whole: install only with stdin and stdout a terminal and a typed y or yes, no flag skips the prompt, without a terminal print the commands and install nothing; the terminal test and prompt are deps seams. D3 whole: the apt route first (update, the candidate query, one install of every package with a candidate, below-floor git or tmux joining and a below-floor candidate left out with its floor, no install with none left, no apt-get reported only), then the command route through bash -o pipefail -c in table order with PATH led by every earlier install entry's bin_dir, failures reported with command and docs link and the next step still running, a program still missing after exit 0 reported with the command's output and the directory variables; D6's apt items (git, tmux, cc via build-essential, gh, curl) install through this apt route. D7 as a decision: every apt-get call and install command through the runner, the terminal, prompt and installs seams of the verb's deps.
Delivers: lym machine setup that installs what is missing after the operator's yes at a terminal and re-checks; docs/getting-started.md naming the verb; the survey's preamble and docs/research/README.md index entry naming gap 5 as acted on; the internal/machinecli package doc naming the setup verb and its terminal gate.
Exports: internal/machinesetup's install flow and its terminal, prompt and install deps seams: called by the report entry in internal/machinesetup and wired by machinecli's productionDeps in this part.

## Scope

The part changes these packages:

- internal/machinesetup (about 850 changed lines)
- internal/machinecli (about 50 changed lines)
- docs (about 10 changed lines)
- docs/research (about 8 changed lines)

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

### D2 — Installing needs a terminal and the operator's yes; nothing else unlocks it

The verb installs only when both stdin and stdout are a terminal and the operator answers `y` or `yes` at its prompt.
No flag skips the prompt.
Without a terminal it reports, prints the commands it would run and installs nothing, so an agent or the orch can run it to diagnose and tell the operator to run it in a terminal.

Bound: the verb installs only what the shipped table and lym's own list in `internal/machinesetup` (new) name, never a command from hub config or any other input; `--language` only selects rows.
The apt route needs `sudo`'s password, typed at the terminal the verb runs in.
The command route runs only the shipped install commands, as the operator's user, with no `sudo`.
The terminal test guards against an agent's accidental call, not against an agent that builds a terminal:
an agent's Bash tool call has no terminal, as `test -t 0` and `test -t 1` both answered in this session's Bash tool (2026-12-14),
and the shell guard refuses the raw `tmux` and `script` commands,
but it does not refuse other routes to a pty: Python's `pty` module on a hub whose `shuttle.deny_python` is false, as the python row's preset sets it,
`expect`, `unbuffer` and `ssh -t`.
An agent that takes such a route and answers the prompt runs the command route with no password in its way.
The scripts the install commands fetch are vendor code fetched at run time with no checksum, and what they do is outside lym's bound;
that is why each runs only after the operator's yes, and as the operator's user.

Rationale: installing system packages is an operator act; a terminal with a typed yes keeps agents out of an accidental install without a new guard row.

### D3 — Two install routes: apt for packages, a row's shipped command for the rest

The apt route runs first.
Before the prompt the verb shows `sudo apt-get update -o DPkg::Lock::Timeout=120`
and `sudo apt-get install -y --no-install-recommends -o DPkg::Lock::Timeout=120 <packages>` naming every missing package and every below-floor one, the most it may install.
After the yes it runs the update, then asks apt for each package's install candidate on the fresh lists,
and runs the install for every package with a candidate.
A package without a candidate is left out of the install and reported with its name and docs link, so one unknown package never sinks the batch.
A floor item, git or tmux, that is below its floor joins the package list;
when apt's candidate for it is itself below the floor, it is left out the same way and reported with its floor and docs link.
The candidate is judged by its upstream version, the Debian version without its epoch and revision, against `toolfloor.GitFloor` or `toolfloor.TmuxFloor`.
The re-check judges each floor again.
With no package left to install, the install command does not run.
On a machine without `apt-get`, apt items are reported with their package name and not installed.

The command route: a program whose `machine` entry names an `install` command runs it as the operator's user through `bash -o pipefail -c`, without `sudo`, shown verbatim before the prompt.
pipefail makes a piped command fail when its download fails or `curl` is absent, which a `sh -c` under noble's dash reports as success;
Ubuntu's base install carries bash.
Commands run in table order, each with `PATH` led by the `bin_dir` of every earlier `install` entry in table order, whether or not that directory exists,
ahead of the inherited entries, so rustup's `.cargo/bin`, not apt's `cargo` under `/usr/bin`, serves the later `rustfmt` and `cargo-nextest` commands,
whether this run or an earlier one installed rustup.
Bound: a `rustup` found only outside its `bin_dir`, such as one from an apt package, reads present and is not replaced;
the verb does not judge which `cargo` its toolchain gives, and a failed `cargo-nextest` command is reported with its docs link.

A failed apt step marks the apt items failed and the command route still runs; a failed install command marks its program failed and the next command runs.
The result names each failing command and its program's docs link.
A program still missing after its install command exited 0 is reported with the command's output and the directory variables of the bound below.

Bound: the verb looks for a program in its entry's `bin_dir` only, which is the installer's default directory.
An installer whose directory the operator moved with `UV_INSTALL_DIR`, `XDG_BIN_HOME`, `XDG_DATA_HOME` or `CARGO_HOME`
puts the program elsewhere, and the program reads as missing until a shell whose `PATH` holds that directory runs the verb.

Rationale: apt covers lym's own tools on the Ubuntu 24.04 baseline `internal/toolfloor` sets, and no language row's program:
the Go, .NET and Node.js toolchains a hub runs are picked per hub or must be an official distribution (D4).
uv and Rust ship user-level installers, and those installers put their programs in a home directory a running process's `PATH` lacks.

### D7 — Every outside effect goes through the verb's deps

Each version probe, `apt-get` call and install command starts through one runner in `internal/machinesetup` (new) that logs the spawn and its end through `internal/logger` and waits on the process.
The runner, the terminal test and prompt, the `PATH` lookup, the hub reads, and the token, login and kernel judges of D6 are seams of the verb's deps,
so tests start no real process and read no real token, account or kernel.

Rationale: `PATTERN-child-processes` asks the logged, waited spawn, and `internal/machinecli`'s doc asks every verb's outside effects behind its deps.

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

- A vendor installer's URL or behaviour can change upstream; the row's `docs` link is the fallback the report names.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - overview-says-setup-installs-nothing (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1, D2, D3, D7: one tier0 table test of the install flow with a fake runner and terminal covers:
  no terminal (no install command started, the commands printed, non-zero exit while an item is missing);
  answer `n` or empty (no install command);
  answer `y` (`sudo apt-get update`, then the apt candidate query, one `sudo apt-get install` naming every missing package with a candidate,
  then each install command in table order with `PATH` extended by earlier `bin_dir`s, then the re-check);
  a package without a candidate reported and left out of the install;
  a failed apt step with the command route still running, and the result naming the failing command;
  every install command handed to the runner as `bash -o pipefail -c` with the command;
  a failed download (the fake runner fails the command), the program marked failed, naming its command and docs link;
  a program found only in its `bin_dir` after install counted present with the new-shell hint;
  `rustup` present only in its `bin_dir` before the run, not installed again, and the `cargo-nextest` command run with that `bin_dir` on `PATH`;
  apt's `cargo` on `PATH` and no `rustup`, rustup-init run, then the `cargo-nextest` command run with `.cargo/bin` first on `PATH`;
  a `rustfmt` found in its `bin_dir` whose probe fails, read missing and its command run;
  git below its floor joining the apt list, and left out and reported with its floor when apt's candidate is below it too;
  no `apt-get` on the machine, apt items reported only.
- Review: `docs/getting-started.md` tells the operator to run `lym machine setup` in a terminal after building lym and again after `lym fabric clone`.
- Review: the survey's status stays `open`; its outcome and its index entry in `docs/research/README.md` name gap 5 as acted on by this change, with the other gaps open.
- Review: the `internal/machinecli` package doc names the `setup` verb and its terminal gate.
