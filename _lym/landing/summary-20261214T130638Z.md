# Let `lym machine setup` install what is missing after a terminal yes

`lym machine setup` reported what a machine lacks and installed nothing.
It now installs every item that is missing or below its floor and has an install route, then checks every item again.

## What it does

- When an item with a route needs an install, the verb shows the commands it would run and asks `Install? [y/N]`.
  It runs them only while stdin and stdout are both a terminal and the answer is `y` or `yes`.
  No flag skips the question.
  Without a terminal, or with any other answer, the result lists the commands under `install_commands`, says why none ran under `install_skipped`, and installs nothing.
- **apt route, first.**
  The commands shown name every missing or below-floor package, the most the install may install.
  After the yes it runs `sudo apt-get update -o DPkg::Lock::Timeout=120`, reads each package's candidate with `apt-cache policy` under `LC_ALL=C`,
  then runs one `sudo apt-get install -y --no-install-recommends` of every package with a candidate.
  A package without a candidate is left out and reported.
  git or tmux below its floor joins the list; when apt's candidate, judged by its upstream version, is itself below the floor, it is left out and reported with the floor.
  With no package left the install does not run.
  On a machine without `apt-get`, apt items are reported with their package and not installed.
- **Command route, second.**
  Each table program's `install` command runs through `bash -o pipefail -c`, as the operator's user, in table order.
  Its `PATH` is led by the `bin_dir` of every earlier install entry in table order, present or not, ahead of the inherited `PATH`.
  So a rustup under `~/.cargo/bin` serves the later `rustfmt` and `cargo-nextest` commands ahead of a system `cargo`.
- A failed apt step reports every apt item with the failing command, and the command route still runs.
  A failed install command reports its program with its command, output and docs link, and the next command runs.
  A program still missing after its command exited 0 is reported with the command's output and the values of `UV_INSTALL_DIR`, `XDG_BIN_HOME`, `XDG_DATA_HOME` and `CARGO_HOME`.
- After an install, `installed` is true and the items are those of the second check, so the exit code reflects the machine after the install.

## Design decisions

- The install flow is `machinesetup.Setup`, built on the existing `Report`.
  Each item carries its route in unexported fields: its apt package, its install command, its absolute `bin_dir` and, for git and tmux, the check of an apt candidate against the floor.
- Every outside effect is a seam of `machinesetup.Deps`: `Terminal`, `Confirm`, `Install` and `Getenv` join the report's seams.
  `HostDeps` fills them, so `machinecli`'s production deps wire them unchanged.
- `RunInstall` is a second runner beside `RunProbe`, since an install step differs from a probe in three ways.
  It has no time bound, because `cargo install` can build for many minutes.
  It reads the terminal, so `sudo` asks for its password there.
  It streams the step's output to standard error and keeps standard output for the JSON result.
  It logs the spawn and end through the logger and waits, as `PATTERN-child-processes` asks.
- The candidate query goes through `RunProbe`, the bounded runner, since it only reads.
- The floor of an apt candidate is judged by giving `toolfloor`'s own checks a version line built from the upstream version.
  This needs no new export from `toolfloor`, and a candidate whose version does not parse is admitted, as a found program's is.
- The variables that move an installer's directory are one named list in Go.
  They are installer settings, not program or package names, so the language table holds none of them.
- Bound: the terminal test stops an agent's accidental call, not an agent that builds a terminal for the verb.
  The vendor scripts the install commands fetch run unverified; they run only after the yes and only as the operator's user.

## Tests

`TestSetup` in `internal/machinesetup` is one table test over a fake machine, with a fake runner that records every install step and apt-cache query.
It covers:
- no terminal;
- an answer of `n` and an empty answer;
- a yes that runs apt and then a command, re-checking afterwards;
- a package without a candidate;
- git below a floor that apt cannot meet;
- a failed apt step;
- a failed download;
- a program still missing after exit 0;
- an up tool found only in its `bin_dir` that leads a later command's `PATH`;
- a system `cargo` with no up tool;
- a formatter whose probe fails;
- no `apt-get`.

The report test's table gained an `omega` row of three install programs sharing one `bin_dir`, which stands in for the Rust row.

## Docs

- `docs/getting-started.md` tells the operator to run `lym machine setup` in a terminal after building `lym` and after each `lym fabric clone`.
- The harness gap survey's outcome and its index entry name gap 5 as acted on, with the survey still open for its other gaps.
- The `machinecli` and `machinesetup` package docs and the verb's help describe the install and its terminal gate.

## Merge danger

**Door:** two-way
**Blast radius:** machinesetup
