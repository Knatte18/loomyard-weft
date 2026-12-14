```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I tested each claim, guard and ordering promise in the decision record and support log against a concrete counterexample.

**Findings**

1. **BLOCKING** — Constraints (the Go claim) and D3/D4 (Go row through apt `golang-go`).
   - **Summary:** The claim that a Go hub whose `go.mod` needs a newer Go "still builds" because `GOTOOLCHAIN=auto` fetches the toolchain is false for lym's own gate.
   - **Evidence:** `gocmdenv.LocalReadOnly` sets `GOTOOLCHAIN=local`. Its package doc says it exists "so the module's own files choose neither the Go release that runs…".
   - **Who uses it:** `internal/gatecli/green.go` (tier runs), `internal/gaterun/prebuild.go`, `internal/gaterun/sourcekey.go` and `internal/impactset/{derive,mains,guards}.go`.
   - **Counterexample:** On noble, apt installs Go 1.22. A Go hub's `go.mod` says `go 1.26`, like lym's own. Every tier run and impact derive then refuses with "go.mod requires go >= 1.26". After `lym machine setup` reports success, the hub's gate fails.
   - **Fix:** Use a route that installs the Go release the hub needs, such as go.dev's tarball, which means a user-level install. Otherwise the go row has no apt route, the item checks the hub's `go.mod` version and the report names the docs. Either way the Constraint must be corrected.

2. **MEDIUM** — D3 (one combined `apt-get install` for every missing package).
   - **Summary:** One package that apt cannot find fails the whole batch.
   - **Counterexample:** A Debian 12 machine with apt has no `dotnet-sdk-8.0` in its archive, since Microsoft's feed is separate. A Debian 12 machine missing tmux and dotnet gets "Unable to locate package dotnet-sdk-8.0", so tmux is not installed either. D2 then stops the sequence.
   - **Why the record misses it:** It covers only "a machine without `apt-get`". It assumes the noble archive but neither checks the distribution nor checks each package's candidate (for example with `apt-cache policy`).
   - **Fix:** Bound the apt route to packages that have an install candidate, and report the rest.

3. **MEDIUM** — D3 (no order or dependency between user-level install commands) and the Rust open risk.
   - **Summary:** `cargo-nextest`'s install needs `cargo`, which rustup has just put in `~/.cargo/bin`. That directory is not on the verb's own `PATH` or the child's.
   - **Counterexample:** Both are missing. rustup succeeds, then the nextest command fails with "cargo: not found". D2 then stops the sequence.
   - **Why the record misses it:** It promises "in order" only for apt-before-install. It says nothing about the order of programs within a row, or about the `PATH` for later commands after an earlier one installs into a home directory.

4. **MEDIUM** — D3 (re-check on `PATH` after install) and D1 (exits non-zero while an item is missing).
   - **Summary:** A successful uv or rustup install is reported as missing, and the verb exits non-zero.
   - **Counterexample:** On a fresh machine `~/.local/bin` and `~/.cargo/bin` were not on `PATH` at login. The installers edit the shell profile, but the running process's `PATH` does not change.
   - **Why the record misses it:** It classes this as "reported with the docs link's way forward", the same as a failure. The way forward is to open a new shell, not to read docs, and the exit status reports a failure that did not happen.
   - **Fix:** State the bound. Either look in the installer's known target directory, or name "open a new shell" as the way forward.

5. **MEDIUM** — D2 ("An agent's Bash call has no terminal").
   - **Summary:** The claim holds for the Bash tool but is unpinned.
   - **Pin:** In this session `test -t 0` and `test -t 1` both answered not-a-tty.
   - **Gap:** The bound rests on that tool fact plus the shell guard's refusal of raw `tmux` and `script`. The guard rows are what stop an agent from getting a pty, and the record names neither the observed result nor the guard rows.
   - **Second hop:** A pane typing path such as `lym reed` send could type into an operator's own pane. PATTERN-reed-panes guards typed text, which holds it, but the record should cite the guard rows and the observed result.

6. **LOW** — D6 (`shuttle.tenting` read "when a live hub has" it on).
   - **Summary:** It is unclear which layer is read.
   - **Counterexample:** A beam worktree's layer turns tenting on while the prime's is off. Reading only the prime's config skips the kernel items, though that worktree's sessions are tented.
   - **Fix:** Name the layer, or read every worktree the machine owns.

7. **LOW** — D2/D3 (`sudo apt-get` run in sequence).
   - **Summary:** On a freshly installed Ubuntu, unattended-upgrades holds the dpkg lock during first boot.
   - **Counterexample:** `apt-get install` fails at once with "Could not get lock /var/lib/dpkg/lock-frontend", the sequence stops, and the operator sees an install failure on the exact case the verb targets.
   - **Fix:** Pass `-o DPkg::Lock::Timeout=<n>`, or state the bound.

8. **LOW** — Constraints (gate.farm.toolchains rows "count, since a hub's gate runs those languages on this machine too", in the Auto-mode assumptions).
   - **Summary:** The template's own wording supports the assumption only partly.
   - **Evidence:** `internal/gateslot/template.yaml` and `config.go` say "toolchains a tier run needs on PATH on the farm", and "the farm gets this machine's version of each". So the machine needs them locally too.
   - **Status:** It holds. I list it only because the assumption is stated as a fact without citing that line.

**Claims I attacked**

- D1, works from any directory: held.
- D1, `--language` refuses a name that is no row: held.
- D1, exits non-zero while an item is missing: broken, see finding 4.
- D2, bound to the shipped table and lym's own list, never hub config: held, since `--language` only selects rows.
- D2, no agent installs through it (agents have no terminal): held but unpinned, see finding 5.
- D2, a refused sudo stops the sequence: held. The same rule turns findings 2, 3 and 7 into whole-run stops.
- D3, apt for packages and the row's command for the rest: broken, see findings 1, 2 and 3.
- D3, re-check on `PATH`: broken, see finding 4.
- D4, a required block keeps a later row honest: held. The open risk with the Rust row is handled by the tier0 parser refusal.
- D4, `apt` and `install` exclude each other: held.
- D5, live hubs come from the registry, and a config that fails to load is a warning: held.
- D5, `gate.farm.toolchains` rows are needed locally: held, see finding 8.
- D6, the tenter package is already imported: held. `internal/tenting/grantssections.go` imports `github.com/Knatte18/tenter/tenter`.
- D6, the tenting layer: unclear, see finding 6.
- D7, every spawn is logged and waited on: held as designed.
- Constraint, noble package versions: held from knowledge, but unpinned to a source the record cites.
- Constraint, Go `GOTOOLCHAIN=auto`: broken, see finding 1.

**Tool calls**

- `test -t 0/1`, a grep for the tenter import, a grep for `GOTOOLCHAIN`, and the gateslot toolchains doc and template. My context lacked the TTY fact, the import site, whether the gate pins GOTOOLCHAIN, and what the toolchains key means.
- A grep for `gocmdenv.Local` callers and `internal/gocmdenv/doc.go`. My context lacked whether gate tier runs use `GOTOOLCHAIN=local`.
