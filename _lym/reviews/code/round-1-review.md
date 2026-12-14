---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/restart_linux.go:18
    summary: "On a farm's first update from lymfarm, a swapped lym start whose start probes fail restores the old lymfarm and execs it as `farm serve ... -swapped`, which lymfarm exits 2 on, so the farm is left with no server"
    fix: "In `restartAs` (internal/farmserve/restart_linux.go), build the argv as `[binary, farmwire.ServeMode, args without -swapped..., farmwire.SwappedFlag]`, the bare form, instead of opening it with `farmwire.FarmCommand`. lym's `farmModeArgs` (cmd/lym/farm.go) already runs a bare first argument `serve` as a farm mode, and the removed lymfarm's `main` ran only that form, so the restart then works whether `serve.go`'s `serveHeld` hands it the update's lym or the binary `restorePrevious` put back. Add one comment line above the argv saying the bare form is kept so a previous binary of the old lymfarm program still restarts. Extend the last sentence of `farmModeArgs`'s doc comment and the matching sentence in pattern/PATTERN-cli-cobra.md to say the server also restarts in the bare form. Unverified: whether any test asserts the restarted server's argv opens with `farm`. A search of `*_test.go` for `ServeMode` and `FarmCommand` in argv checks of the server process should be made before the edit. A test with a previous binary that refuses the `farm` word needs a stand-in no kit holds today, so the fixer may leave that test out."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: tools/deploy/main.go#lymProgram
    summary: "The farm server is no longer static for every build: a dev hub sends its dynamically linked dev lym, where lymfarm was always built with CGO_ENABLED=0, against the record's same-behaviour goal, and the Loosened-Check trailer for TestBuildCommand_FarmIsStatic names only the production lym"
    fix: "Two choices, for the run's parent. (1) Build the dev lym statically too outside macOS: in `lymProgram` (tools/deploy/main.go) set `lym.buildTags, lym.linkFlags = staticBuildTags, staticLinkFlags` whenever `runtime.GOOS != \"darwin\"`, dev or not. Then change the `DevLym` row of `TestBuildCommand_ProductionLymLinksStatically` (tools/deploy/main_test.go) to expect the static argv with the dev stamp, and its doc comment, which says the dev lym carries none of the static flags. Unverified: how long a static dev build takes against today's dev build. (2) Accept that a dev hub's farm may refuse a dev lym whose C library the farm machine lacks, as the change description's design decision says, recorded as a ruling on this run."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: cmd/lym/farm.go#farmModeArgs
    summary: "No test drives the bare `serve` and `--probe` forms that a farm still running lymfarm uses to probe and restart into the hub's lym; a break there strands every such farm until it is re-paired, and the diff moved every test argv to the `farm` form"
    fix: "Add a tier-0 table test `TestFarmModeArgs` in a new cmd/lym/farm_test.go (package main, `tiergate.Require(t, 0)`, `t.Parallel()`), with literal rows for `farmModeArgs`: `[farm serve -slots 2]` gives `[serve -slots 2]`, true; `[serve -slots 1 -swapped]` gives the same slice, true; `[--probe -test-root /x]` gives the same slice, true; `[farm]` gives an empty slice, true; `[gate farm listen]` gives nil, false; `[]` gives nil, false. Compare with `slices.Equal` and the ok flag."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: _lym/landing/summary.md:36
    summary: "The change description says the next update or start moves a migrated lym from `<install dir>/lymfarm` to `<install dir>/lym`, but a start never touches `<install dir>/lymfarm`: the start script fetches the hub's build to `<install dir>/lym` and leaves the old file in place"
    fix: "Replace the sentence at _lym/landing/summary.md:36 with: The old server puts lym at its own path, `<install dir>/lymfarm`. The next update keeps that file as `lymfarm.previous`, which the server removes at its first connection, and puts the new build at `<install dir>/lym`. A start while no server runs fetches the hub's lym to `<install dir>/lym` and leaves `<install dir>/lymfarm` in place."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/main.go:9
    summary: "The package doc says only that a first argument `farm` runs the farm modes, while `main` also runs a bare first argument `serve` or `--probe` as one"
    fix: "After the package doc line at cmd/lym/main.go:9, add: `// So does a bare first argument serve or --probe, the forms a farm server of the separate lymfarm program runs an update in.`"
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymrelease/manifest.go:25
    summary: "Four comments and messages still speak of the binaries, though a release and a deploy now carry lym alone"
    fix: "Make these four edits. (1) internal/lymrelease/manifest.go:25: change `the binaries are built for` to `lym is built for`. (2) tools/deploy/main.go:1: change `builds and installs the binaries` to `builds and installs lym`. (3) tools/deploy/main.go:119: change the message `the binaries are installed and no release is written` to `lym is installed and no release is written`. (4) tools/deploy/release.go:146: change `of the binaries installed in destDir` to `of the lym installed in destDir`."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmlisten/update_test.go:78
    summary: "The test name TestAFarmIsSentTheFarmServerBinaryBesideLymWhenItsBuildDiffers still describes a binary beside lym, while the listener now sends the hub's own lym"
    fix: "Rename the test at internal/farmlisten/update_test.go:78 to `TestAFarmIsSentThisHubsLymWhenItsBuildDiffers`."
---

### [MEDIUM] A failed swapped start after the first lymfarm-to-lym update leaves the farm with no server

**Location:** internal/farmserve/restart_linux.go:18

**Issue:** The farm is still running the old `lymfarm` and takes the hub's lym as an update.
The old server's swap renames itself to `lymfarm.previous`, puts lym at `<install>/lymfarm` and restarts it in the bare form `serve ... -swapped`, which `farmModeArgs` accepts.
Suppose that swapped start's probes then fail.
`serveHeld` (internal/farmserve/serve.go:246) calls `restorePrevious` (internal/farmserve/update.go:482), which renames `lymfarm.previous` over `opts.RunnerBinary` and returns that path.
`Run` (serve.go:193) then calls `restartAs`, which now execs `<install>/lymfarm farm serve ... -swapped`.
The restored binary is the old lymfarm, whose `main` knew only bare modes (deleted cmd/lymfarm/main.go, `exitUnknown`), so it exits 2.
By then the lock is released, the previous binary is used up and the build is recorded as refused.
The next start script looks only at `<install>/lym` and `lymfarm.previous`, so it never tries the restored lymfarm.
The rollback the farmserve doc promises, putting the previous binary back and restarting as it, fails on exactly the migration path the record asks to work with no operator step.

### [MEDIUM] A dev hub's farm server is no longer static

**Location:** tools/deploy/main.go#lymProgram

**Issue:** The record asks that `lym farm serve` keep lymfarm's behaviour.
lymfarm was built with CGO_ENABLED=0, for dev and production alike, so it ran whatever the farm machine's C library.
The hub now sends its own lym through `selfexec.LymBinary`.
A dev deploy builds that lym with cgo and no static flags; the kept `DevLym` row of `TestBuildCommand_ProductionLymLinksStatically` pins this.
A dev hub on a machine with a newer C library than the farm's therefore has its build refused by the farm's probe.
The change description names this as a design decision, but the record does not carry it.
The `Loosened-Check` trailer for `TestBuildCommand_FarmIsStatic` cites only the production lym's static flags.
Either a dev build links statically too, or the parent accepts the gap.

### [MEDIUM] The bare compatibility forms have no test

**Location:** cmd/lym/farm.go#farmModeArgs

**Issue:** A farm still running lymfarm moves to lym only because lym runs a bare `--probe` (the old update probe and old start scripts) and a bare `serve` (the old restart and old start scripts) as farm modes.
The diff moved every test argv in farmserve, farmlisten, gatecli and farmkit to the `farm serve` and `farm --probe` forms.
No test now runs either bare form.
A later change to `farmModeArgs` or to `main`'s dispatch order would strand every farm paired before this change, and only a re-pairing on each farm machine would recover it.
That guards the record's migration requirement, so the gap is a test-economy finding, MEDIUM at most.

### [LOW] The change description says a start moves the migrated lym, and it does not

**Location:** _lym/landing/summary.md:36

**Issue:** The start script's `server=` is `<install>/lym` and `install_fetched` moves only that file (internal/gatecli/pair.go:734-739, 811).
A start while no server runs therefore fetches the hub's lym to `<install>/lym` and leaves the migrated `<install>/lymfarm` on disk.
Only an update's `swap` moves it, to `lymfarm.previous` (internal/farmserve/update.go:398-410).

### [LOW] The cmd/lym package doc does not name the bare farm modes

**Location:** cmd/lym/main.go:9

**Issue:** `farmModeArgs` (cmd/lym/farm.go:104-112) takes a bare first argument `serve` or `--probe` as a farm mode as well as `farm <mode>`.
The package doc names only `farm`, so a reader of the package doc does not learn that `lym serve` and `lym --probe` are taken ahead of the cobra root.

### [NIT] Plural "binaries" wording left in the release and deploy code

**Location:** internal/lymrelease/manifest.go:25

**Issue:** A release and a deploy now carry one binary.
Four places still say "the binaries": internal/lymrelease/manifest.go:25, tools/deploy/main.go:1, tools/deploy/main.go:119 and tools/deploy/release.go:146.

### [NIT] A stale test name in farmlisten

**Location:** internal/farmlisten/update_test.go:78

**Issue:** The test now checks that the listener sends the hub's own lym, with `downWith("cannot read its own lym binary")`.
Its name still says the binary sits beside lym.

## Rejected

- Release skew with an older receiver: no farm-side code sends a `FrameReleaseOffer` or release chunks (only farmlisten receives them), so no older caller is ever offered a release without a `lymfarm` part. A manifest signed before the change still decodes, because `Verify` uses a plain `json.Unmarshal`.
- A typed `lym serve` or `lym --probe` on a hub machine now runs the farm start path. This follows from the bare forms the migration needs, and that start ends at the failed start probes. Not raised.
- What lym's package initialisers bring to the farm: the `init` functions in logger, clihelp, fabricengine, claudeengine and shellguard do no I/O beyond the `LYM_LOG_*` environment, which lymfarm read through logger too. Not a defect.
- Binary size: the installed lym is 95,823,488 bytes and lymfarm 12,370,525 (checked in the Go bin dir). Both fit the 512 MiB update bound (`maxUpdateBytes`), the listener's 5-minute bootstrap bound and the start script's 300-second fetch.
- The five other `Loosened-Check` trailers: each names a check whose subject the diff removed (the lymfarm release part, the lymfarm resolver, the two-program deploy order, pair's missing-lymfarm refusal, the ProductionFarm row). They hold.
- Scope: every change traces to a goal point of the record or is an edit one forces (code-scope lens). No unrequested scope and no unbuilt goal point.
- A server migrated at `<install>/lymfarm` gets no start-script fallback when a fetch fails (code-correctness lens, finding 2). A fetch fails only when the hub's listener is unreachable, and then a running server could not serve the hub either. The leftover file is harmless. Only the change description's claim about it is raised, as F4.
