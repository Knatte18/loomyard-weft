---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/language.go#uvPythonToolchain.wayForward
    summary: For a .venv whose interpreter is no uv-managed CPython, the way forward sends the user to re-run the hub's build step, which with uv's default interpreter discovery can remake the .venv from the same system CPython
    fix: "In internal/farmlisten/language.go, make uvPythonToolchain.wayForward open with installing the CPython before the .venv is made, so a re-run of the build step picks a uv-managed interpreter. With a build command: fmt.Sprintf(\"install a CPython with `uv python install`, then make the .venv of %s by running the hub's build step there: `%s`\", worktree, build). With none: fmt.Sprintf(\"install a CPython with `uv python install`, then make the .venv of %s with `uv venv`\", worktree). Update the expected strings this text feeds: internal/farmlisten/state_test.go rows AnAnchorWithNoReadableToolchainNamesWhatItLacksAndTheBuildStep, PythonThroughTheBuildStep and PythonWithNoBuildStep, and the want in internal/gatecli/farmroute_test.go TestFarmBar_AnUnreadableToolchainStaysLocalNamingTheBuildStep. Unverified: that uv's default python-preference falls back to a system CPython when no managed install exists; the uv on this machine was not driven to confirm it."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:48
    summary: The docs say the unread-toolchain line prints whatever beam.gate_host says, but farmBar checks the toolchain only after every earlier bar, so a call whose host is local never prints it
    fix: "In docs/gate-farm.md:48 replace 'whatever `beam.gate_host` says' with 'on an `auto` call as on a `farm` one'. In docs/python-hub.md:227 replace 'it prints whatever `beam.gate_host` says' with 'it prints on an `auto` call as on a `farm` one'. In internal/gatecli/farmroute.go, farmBar's doc comment line 'That cause is printed whatever the call's host, which printed reports.' becomes 'That cause is printed on a call whose host is auto or farm, which printed reports.'"
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go#anchorToolchainLine
    summary: "The pair line and help text say the hub's tier runs stay on this machine, but a worktree whose toolchain the farm already holds still goes to the farm, and a listener already running may still provision a toolchain it read before"
    fix: "In internal/gatecli/pair.go anchorToolchainLine, change the opening to \"The farm listener reads no %s toolchain in the hub's anchor worktree, so a tier run whose toolchain the farm does not already hold stays on this machine: %s; the farm listener then drains, and the next gate call starts one that provisions it.\" In the pair help text (pair.go:222) change 'so the hub's tier runs stay on this machine until it can be read' to 'so a tier run whose toolchain the farm does not already hold stays on this machine until it can be read'. In docs/gate-farm.md:46 change 'so the hub's tier runs stay on this machine' to 'so a tier run whose toolchain the farm does not already hold stays on this machine'."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:182
    summary: "The way forward prints only gate.build's command, so on a hub whose build step sets dir or env the printed command run in the worktree runs in the wrong directory or without that environment"
    fix: "In internal/gatecli add one helper, buildCommandLine(step gateslot.BuildStep) string, that returns step.Command alone when Dir and Env are empty, and otherwise a runnable shell line: 'cd <Dir> && ' when Dir is set, then each Env entry as KEY=value in sorted key order, then the command. Pass buildCommandLine(cfg.Build) in place of cfg.Build.Command at internal/gatecli/farmroute.go:182, internal/gatecli/farmroute.go:386, internal/gatecli/pair.go:361 and internal/gatecli/farm.go:147. Quoting of Env values with spaces is unverified against any hub's config and needs shell quoting if a value can hold one."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:181
    summary: A call cancelled during the worktree's toolchain read prints and records an unread-toolchain cause with a .venv way forward, though the toolchain is fine
    fix: "In farmBar's BarNone arm, treat the read error as the bar only while the call's context is live: 'if _, err := e.worktreeToolchain(); err != nil && e.ctx.Err() == nil {'. A cancelled call then falls through to e.dependencyCause() with printed false, as before the change."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farmroute_test.go:180
    summary: TestFarmBar_AnUnreadableToolchainStaysLocalNamingTheBuildStep is a narrow test that TestFarmBar's table can hold as a row, and TestFarmBar drops the printed result of every other row
    fix: "Add a toolchainErr error field and a wantPrinted bool field to TestFarmBar's table; in its loop, settle exe.toolchainErr from tt.toolchainErr inside the toolchainOnce.Do call that already sets exe.toolchain. Move the case into TestFarmBar as a row with the Python hub config, a Build.Command of 'uv venv .venv', the error 'no interpreter', the exact want string the standalone test holds and wantPrinted true. Replace 'got, _ := farmBar' at farmroute_test.go:170 with 'got, printed := farmBar' and assert printed == tt.wantPrinted. Delete TestFarmBar_AnUnreadableToolchainStaysLocalNamingTheBuildStep. Unverified: that the row's want still fails once farmBar's BarNone arm stops checking the toolchain."
---

### [MEDIUM] The Python way forward need not yield a uv-managed CPython

**Location:** `internal/farmlisten/language.go#uvPythonToolchain.wayForward`

**Issue:** `uvInstallOf` fails when the `.venv`'s interpreter lies outside uv's Python directory, as when the `.venv` was made from a system CPython.
The composed way forward then tells the user to run the hub's build step.
The documented build command opens with `uv venv --relocatable --allow-existing .venv` (`docs/python-hub.md:57`), which picks its interpreter through uv's discovery.
With no managed install, that discovery can take the same system CPython again, so the user follows the way forward and gets the same failure.
The text names `uv python install` only as a description of the CPython, never as a step to run first.

### [LOW] "Whatever beam.gate_host says" overstates when the line prints

**Location:** `docs/gate-farm.md:48`

**Issue:** `farmBar` reads the worktree's toolchain only in its `BarNone` arm (`internal/gatecli/farmroute.go:180-183`).
`BarHostLocal` and every other earlier bar return first, so a call whose `beam.gate_host` or `--host` is `local` never prints the line.
`docs/python-hub.md:227` and `farmBar`'s doc comment make the same claim.
The commit message makes it too, which needs no fix.

### [LOW] The pair line claims every tier run stays local

**Location:** `internal/gatecli/pair.go#anchorToolchainLine`

**Issue:** The line says "The farm is provisioned with no %s toolchain, so the hub's tier runs stay on this machine".
`State.ToolchainCause` returns "" when the farm already holds the worktree's toolchain (`internal/farmlisten/state.go:89-91`), so such a run still goes to the farm.
Pair also reads in its own process, and a listener already running on the same address keeps the toolchain it read when it started.
The help text at `pair.go:220-222` and `docs/gate-farm.md:46` repeat the claim.

### [LOW] The printed build command drops the build step's dir and env

**Location:** `internal/gatecli/farmroute.go:182`

**Issue:** `gateslot.BuildStep` carries `Dir`, relative to the worktree root, and `Env` beside `Command` (`internal/gateslot/config.go:164-172`).
The way forward says to run the step "there", meaning the worktree, and prints `Command` alone.
On a hub that sets either field, the printed command run as printed is not the build step.

### [LOW] A cancelled call prints a wrong toolchain cause

**Location:** `internal/gatecli/farmroute.go:181`

**Issue:** `worktreeToolchain` runs its programs under `e.ctx` and caches the error (`internal/gatecli/farmchoice.go:283-287`).
When the call is cancelled during that read, `farmBar` returns the kill or cancel error as an unread toolchain with `printed` true.
`placeRun` then prints it with a `.venv` way forward and records it as the placement cause.
Before the change, the same error reached only `dependencyCause` and printed only on a call that asked for the farm.

### [LOW] A narrow test where a table row fits

**Location:** `internal/gatecli/farmroute_test.go:180`

**Issue:** `TestFarmBar` already builds a Python hub config, a tier and an `execution` per row, and settles the toolchain through `toolchainOnce`.
The new standalone test is one more such case with an error in place of a toolchain.
`TestFarmBar` also discards `printed` (`got, _ := farmBar`), so no row pins that the other bars keep `printed` false.

## Rejected

- `farmattempt.go:522`'s fallback wraps a bare read error with no way forward (lens:code-affected-set, NIT): the diff does not touch it, it still reports the error it gets, and whether any path reaches `runFarm` without `placeRun`'s toolchain check first was not established, so dropping or rewording it is no fix this diff owes.
- `docs/overview.md:1170-1171` leaves the pair summary without the new line (lens:code-affected-set, NIT): `docs/gate-farm.md` documents the line, and nothing requires the overview to list every line pair prints.
- `TestNodeDistRoot` dropped its "official Node tarball" assertion with no `Loosened-Check:` trailer (focus): the way forward moved out of the error by design, and `TestUnreadToolchainCause`'s `NodeFromAnOfficialTarball` row asserts it exactly, so the rubric counts it as held by another test.
- The extra-language warning in `internal/gatecli/farm.go:227` passes a bare directory and an empty build command (focus): the cause still names a way forward for every kind, and the hub's build step makes the hub language's toolchain, not an extra's, so leaving the build command out is right.
- Scope: every change traces to one of the two goal points or is forced by one (lens:code-scope); nothing to raise.
