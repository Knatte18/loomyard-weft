```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every function and branch the diff adds or changes with one concrete case each. I found two LOW findings and one NIT; nothing BLOCKING.

**Function / branch — case run — verdict**

- **`Setup`, `Report` error at the start** — `LiveHubs` fails. The error is returned and nothing installs. Correct.
- **`Setup`, no commands** — every item is present. It returns the report with no `InstallSkipped`. Correct.
- **`Setup`, `!Terminal`** — tmux is missing and there is no terminal. It returns the commands, `noTerminalSkip` and `plan.problems`, and installs nothing. Correct.
- **`Setup`, `Confirm` error** — the prompt write fails. Skipped with the error, no install. Correct.
- **`Setup`, answer check** — `" Yes\n"`, `"n\n"`, `""`, and `"y"` followed by EOF. Trimmed and lower-cased; yes, no, no, yes. Correct.
- **`Setup`, re-check `Report` error after installs ran** — `LiveHubs` fails on the second call. It returns `Result{}` plus the error. The install problems from `runApt` and `runCommands`, and the fact that installs ran, are dropped from the output. **Finding 1.**
- **`Setup`, exit-0 loop** — the step for gamma-tool exits 0 but gamma-tool is still missing. One problem with the output and the directory variables. A failed step is not in `outputs`, so it is not reported twice. Correct.
- **`Setup`, an apt item still missing after `apt-get install` exits 0** — say the package installs a binary under a different name. The re-check item reads missing, but no `InstallProblem` names it or the install command. **Finding 2.**
- **`planInstall`, no apt-get** — tmux is missing and `LookPath("apt-get")` fails. One problem, tmux stays out of `aptItems`. Correct.
- **`planInstall`, PATH lead** — rustup present in its `bin_dir`, rustfmt and cargo-nextest missing. Steps: rustfmt with lead `[.cargo/bin]`, cargo-nextest with `[.cargo/bin]` (deduplicated). rustup gets no step. Correct.
- **`planInstall`, an item with neither `apt` nor `install`** (go, node) — skipped. Correct.
- **`tablePositions`** — `Names()` returns rows in file order (`internal/langtable/langtable.go:546`), so the sort follows table order. Correct.
- **`commands` and `packages`** — cc and build-essential, plus git and tmux. Packages are deduplicated; update comes before install, then the steps. Correct.
- **`runApt`, no packages** — returns nil, no calls. Correct.
- **`runApt`, update fails** — every apt item gets the update command. Correct.
- **`runApt`, candidate query fails** — every apt item gets the `apt-cache policy` command. Correct.
- **`runApt`, `(none)` or unknown package** — a problem, left out of the install. Correct.
- **`runApt`, floor check on the candidate** — `1:2.40.1-1ubuntu1` → `2.40.1` → below floor, so it is left out with the `FloorError` text. `3.4-1ubuntu0.1` → `3.4` → passes. `3.6a-2ubuntu0.3` → `3.6a` → passes. Correct.
- **`runApt`, nothing left to install** — no install call. Correct.
- **`runApt`, install fails** — problems only for the packages it tried to install; the ones already left out are not repeated. Correct.
- **`aptCandidates` on real output** — I ran `LC_ALL=C apt-cache policy git zzznotapkg tmux` on this host. It exits 0 and prints no block for the unknown package. Package header lines are unindented and end in `:`; version-table lines start with a space. The parse yields git and tmux, and the unknown package is absent. Correct.
- **`debianUpstream`** — `1:2.43.0-1ubuntu7.3` → `2.43.0`, `2.43.0` → `2.43.0`, `1.2-rc1-3` → `1.2-rc1`. Correct.
- **`candidateFloor` closure** — the module is on Go 1.26 (`go.mod:3`), so each loop iteration captures its own variable. Correct.
- **`runCommands`, PATH** — inherited `/usr/bin`, lead `[/home/op/.up/bin]` → `PATH=/home/op/.up/bin:/usr/bin`. `exec` keeps the last duplicate `PATH`, so the added entry wins. Correct.
- **`runCommands`, failure** — the error text plus the output; the next step still runs. Correct.
- **`installDirSettings`** — none set, and one set. Both messages are right. Correct.
- **`RunInstall`** — the error path wraps the error with the program and arguments and returns the output tail. The capture buffer grows without a bound until the tail is cut. **Finding 3 (NIT).**
- **`confirmAtTerminal`** — EOF with data returns that data; a read error is returned. The terminal reads in canonical mode, one line per read, so a typed-ahead sudo password is not consumed. Correct.
- **`stdioIsTerminal`** — checks both stdin and stdout. Correct.
- **`runSetup`** — exits 1 on a `Setup` error, otherwise `Complete()` from the re-check decides. Correct.
- **`ownItems` and `programItem`** — the new fields are set without changing state. Correct.

**Findings**

1. **LOW, design** — `internal/machinesetup/install.go:168-171`. If the re-check `Report` fails after installs ran, `Setup` returns `Result{}` plus the error. `runSetup` (`internal/machinecli/setup.go:22-23`) then prints only that error, so the install problems and the fact that installs ran are lost. Evidence: `install.go:166-171`.
2. **LOW, design** — `internal/machinesetup/install.go:174-185` and `runApt` at `:318-322`. An apt package whose `apt-get install` exits 0 but whose item still reads missing or below floor on the re-check gets no `InstallProblem`. Only command-route steps are checked after an exit 0. Evidence: the loop at `install.go:174` ranges over `plan.steps` only.
3. **NIT, design** — `internal/machinesetup/probe.go:81-88`. `RunInstall` holds an install step's whole output in memory before cutting it to `installOutputTail`. A long `cargo install` log grows without a bound. Evidence: `probe.go:81` (`bytes.Buffer`), `:87-88`.

**Tool calls**

- grep of `Table.Names` and the `go.mod` Go version: the manifest did not show the `Names()` order or the Go version that decides the loop-variable capture.
- `LC_ALL=C apt-cache policy git zzznotapkg tmux`: the manifest had no real `apt-cache policy` output or exit code for an unknown package.

I created no throwaway repositories.
