---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/machinesetup/probe.go#RunProbe
    summary: RunProbe's ten-second bound does not hold when the probed program leaves a descendant holding its stdout, since cmd.Output waits on the pipe after the kill and no WaitDelay is set
    fix: "In internal/machinesetup/probe.go, add a named constant beside probeTimeout, such as `probeWaitDelay = time.Second`, documented as the bound on the output read once the probe exits or is killed, and set `cmd.WaitDelay = probeWaitDelay` in RunProbe before cmd.Output(), as internal/proc/memorycap_linux.go:128 does for its own probe. The time package is already imported there."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/machinesetup/probe.go#RunProbe
    summary: the rustfmt probe runs rustup's proxy in the caller's directory and environment, so on a recent rustup it may download and install a toolchain a rust-toolchain.toml names, against D1's only-writes rule and the docs' installs-nothing claim
    fix: "Stop a probe from installing anything. Let a machine entry name the environment its probe runs with: add an optional `probe_env` list of NAME=value strings to machineProgramFile and MachineProgram in internal/langtable/machine.go, refused by parseMachine unless each entry has the NAME=value form, and set `probe_env: [RUSTUP_AUTO_INSTALL=0]` on the rustfmt entry of the rust row in internal/langtable/languages.yaml, so no rustup name is spelled in Go. Widen Deps.Run and RunProbe to take that environment, append it to os.Environ() as cmd.Env in RunProbe, and pass program.ProbeEnv from programItem in items.go; the tmux call passes none. Add one parse-refusal row for a malformed probe_env entry and update the shipped-table pin. Unverified: that rustup 1.28.1 and later auto-install the active toolchain by default and honour RUSTUP_AUTO_INSTALL=0; no rustup is on this machine to check against."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/machinesetup/items.go#tokenItem
    summary: inside a tent CheckToken answers that a host shell is the way forward, but tokenItem always reports the item missing with the fix of running gh auth login or setting GH_TOKEN, which contradicts the owner's way forward that D6 asks the item to carry
    fix: "In tokenItem, use tokenFix only when `errors.Is(err, githubclient.ErrTokenUnresolvable)`. Any other error, the tent refusal among them, sets State to StateRefused and Detail to err.Error() with no Fix, since that error carries its owner's way forward. machinesetup imports internal/githubclient for the sentinel, which PATTERN-github-auth allows, since the token stays in githubclient. Add a row to TestReport in internal/machinesetup/report_test.go whose tokenErr is a non-sentinel error naming a host shell, and assert the refused state and that the line holds no gh auth login. Also make the existing AMissingTokenNamesTheLogin row's tokenErr wrap githubclient.ErrTokenUnresolvable, so the row keeps passing."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/machinesetup/items.go#accountItems
    summary: an account registry that does not read gives a refused item with the raw error and no way forward, though D6 asks every refusal to carry one
    fix: "In accountItems' error branch, set Fix to `fix the account registry file the error names, then run lym machine setup again` when err.Error() holds no `way forward:`, as shuttleengine.TentingUnreadable does for a config error, and leave it empty otherwise."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/langtable/langtable_test.go#TestShipped_MachineBlockOfEachRow
    summary: a pinned row that the shipped table does not hold, such as a renamed row, is skipped by the per-row loop instead of failing, so the pin passes silently
    fix: "In the per-row loop of TestShipped_MachineBlockOfEachRow, replace `row, _ := langtable.Shipped().Lookup(tt.row)` and its nil-block `continue` with `row, ok := ...; if !ok { t.Errorf(\"Shipped().Lookup(%q) found no row; want one\", tt.row); continue }`, then continue on a nil Machine as now, since the first loop already reports it."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/toolfloor/doc.go:7
    summary: the toolfloor package doc says gitexec and reedengine run the probes, but machinesetup now runs tmux's version probe itself and reports an unparseable line as item detail instead of a Warn
    fix: "Reword internal/toolfloor/doc.go line 7 so it names no fixed set of callers, such as `its callers run the probes, keep their own process caches and decide how to report an unparseable line.`"
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/machinesetup/probe.go#HostDeps
    summary: git's version line goes through gitexec.VersionLine rather than D7's one machinesetup runner, which PATTERN-gitrepo-client-boundary requires, but no commit of the range carries the Pattern-Departure trailer that records the difference
    fix: "Add a new commit, with no amend, whose message carries `Pattern-Departure: PATTERN-gitrepo-client-boundary`, with a reason line saying git runs only through gitexec, so machinesetup reads git's version line through gitexec.VersionLine instead of RunProbe. An empty commit (`git commit --allow-empty`) suffices when no code changes ride with it."
---

### [MEDIUM] RunProbe's bound fails when a descendant keeps the output pipe open

**Location:** `internal/machinesetup/probe.go#RunProbe`
**Issue:** `exec.CommandContext` kills only the direct child at the ten-second timeout.
`cmd.Output()` then waits for the stdout copy to finish, and a descendant that inherited the pipe keeps it open.
With no `cmd.WaitDelay`, `lym machine setup` can hang without bound.
The focus asked whether the runner's bound holds in this case; it does not.
The repository already sets `WaitDelay` for this case in `internal/proc/memorycap_linux.go:128` and `internal/desktophook/window.go:103`.
The other runner questions settle as no defect:
spawn and end are logged through `internal/logger`, and the runner waits.
`tmux -V` starts no server, and no PATTERN entry reserves that read for reed.

### [MEDIUM] The rustfmt probe may install a Rust toolchain

**Location:** `internal/machinesetup/probe.go#RunProbe`
**Issue:** The rust row's `rustfmt` entry probes `~/.cargo/bin/rustfmt --version`, which is rustup's proxy.
`RunProbe` runs it with the caller's working directory and environment, and the verb runs from any directory.
A recent rustup auto-installs the toolchain that a `rust-toolchain.toml` in that directory names when it is missing, and the ten-second kill may cut the download off partway.
That is an install and a write outside D1's only writes, the token cache and the registry seed, and it contradicts the "installs nothing" of `internal/machinesetup/doc.go` and the verb's help text.
The rustup behaviour is unverified on this machine, which the fix records.

### [MEDIUM] Inside a tent the token item names the wrong way forward

**Location:** `internal/machinesetup/items.go#tokenItem`
**Issue:** `githubclient.CheckToken` answers inside a tent with "run the command from a host shell".
`tokenItem` turns every error into `missing` with the fix of running `gh auth login` or setting `GH_TOKEN`.
An operator inside a tent who follows that fix changes nothing.
D6 says a refusal is reported with the way forward its owner names.

### [LOW] An unreadable account registry gives no way forward

**Location:** `internal/machinesetup/items.go#accountItems`
**Issue:** The error branch reports `refused` with the raw error and no fix.
The registry's error may name no step, and then the operator is left with none.

### [LOW] The shipped-table pin skips a row it cannot find

**Location:** `internal/langtable/langtable_test.go#TestShipped_MachineBlockOfEachRow`
**Issue:** `Lookup`'s found flag is discarded.
A row that is missing or renamed yields a nil block, and the loop `continue`s, so its pinned programs are never compared.

### [LOW] toolfloor's doc names a stale set of probers

**Location:** `internal/toolfloor/doc.go:7`
**Issue:** The doc says gitexec and reedengine run the probes and own the Warn.
machinesetup now runs tmux's version probe and reports an unparseable line in the item's detail.

### [LOW] The git version read departs from D7 with no trailer

**Location:** `internal/machinesetup/probe.go#HostDeps`
**Issue:** D7 asks for one runner for the version probes this part starts.
The git read goes through `gitexec.VersionLine`, which `PATTERN-gitrepo-client-boundary` requires, and the constraint wins.
Only the change description gives the reason.
The rubric asks for the difference to be recorded in a `Pattern-Departure:` trailer.

## Rejected

- code-scope's extra `parseMachine` refusals (no name, invalid `bin_dir`): D4 lists the refusals it requires but forbids none beside them. A program with no name cannot be looked up, and a `bin_dir` of `..` would point the presence check and the new-shell hint outside the home directory. Both are guards a parser of the table needs, not new behaviour.
- The unreadable `legacy_tiocsti` file that code-correctness mentioned in passing: such a kernel predates Landlock ABI 9, so the Landlock item already refuses it with tenter's way forward.

## Focus verdicts

- D1's writes: `hubregistry.Open` and `Live` only read, `hubSetupNeeds` loads config without writing, and `CheckToken` and the accounts read write only the token cache and the registry seed. The one exception is the rustfmt probe (F2).
- `setupDeps` and `hubSetupNeeds` are checked by no test. The rubric files no missing test for a single case outside its critical classes, and a wrong seam lands no code and corrupts no record, so this is no finding.
- In the needs loop, `gateslot.LoadConfig` already refuses an empty or unknown scoper and a repeated toolchain, so the warning's "farm toolchain" wording only ever meets a real toolchain name. Warnings do not change the exit code, as D5 asks.
- What the operator sees: at a terminal, the operator audience routes the envelope through `output.Summary`. That renders each item as `name: line`, one per line, with the warnings as note lines and the `--envelope` footer. This matches D1 and `Item.Line`'s comment.
