---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/areaboot.go#RefuseHubDaemonInTent
    summary: The tent refusal at the farm listener and farm start sites names `lym beam start` as the way forward, but no beam start or dobby path starts a farm listener or a farm start, so the named step does not start the refused daemon
    fix: "Give RefuseHubDaemonInTent and RefuseHubDaemonFromSession in internal/hubgeom/areaboot.go a wayForward string parameter that the refusal's text ends with, in place of the fixed `lym beam start` clause. RefuseSpawnOutsideArea (the creel daemon and the dobby) passes \"run `lym beam start` from a host shell outside any tent\". In internal/gatecli, startFarmListener (pair.go:514), runFarmStart (farmssh.go:487) and startFarmInBackground (farmssh.go:544) pass \"run `lym gate farm start` from a host shell outside any tent\": runFarmStart reaches ensureFarmListener through startFarmOverSSH (farmssh.go:351-355), so it starts the listener and the farm. runFarmPair (pair.go:161) passes \"re-run `lym gate farm pair` from a host shell outside any tent\". Update TestRefuseHubDaemonInTent in internal/hubgeom/areaboot_test.go to pass a way forward and assert it is named."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/spawn.go#SpawnDetachedPush
    summary: The run pusher that every fabric commit starts through SpawnDetachedPush still starts inside a tent; the goal names the run pusher, and the summary leaves this spawn for a follow-up with no ruling behind the exclusion
    fix: "In SpawnDetachedPush in internal/fabricengine/spawn.go, return nil without spawning when the process runs inside a tent, beside the FABRIC_SKIP_GIT and FABRIC_SKIP_PUSH check, and state it in the doc comment, as boardengine.SpawnSync now does. PATTERN-fabric-boundary keeps fabric from importing what lies above it: unverified whether internal/tenting is importable from fabricengine under that pattern's test. If it is not, read os.Getenv on a named constant fabric owns whose value equals tenting.InsideEnv, pinned equal by a test. The dobby's tick restarts the pair targets (internal/beamcli/dobbydeps.go restartHubPushers), so the commit's push still happens. Add a row to the existing SpawnDetachedPush test, if one exists, rather than a new test. Then drop the summary's Design-decisions bullet that excludes this spawn."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:58
    summary: The Blast radius line says shuttle, but the diff changes what the gate's farm starts, creel's daemon start, the dobby start through RefuseSpawnOutsideArea, and the board and run pushers do inside a tent
    fix: "In _lym/landing/summary.md, change the `**Blast radius:**` line to `**Blast radius:** hub`. The line holds one word alone."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:544
    summary: startFarmInBackground refuses before it reads the listener and computes whether a start is due, so a tented gate call with a live, connected listener logs a cannot-start warning on every call though no start would have happened
    fix: "In startFarmInBackground in internal/gatecli/farmssh.go, move the RefuseHubDaemonInTent call from before readListener to just after the `if !due { return nil }` block and before the start stamp is written, so the refusal fires only when a start would have been made. Update the doc comment line to say it refuses inside a tent when a start is due."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/start.go:172
    summary: Inside a tent, starter.start and boardengine.SpawnSync skip the pusher silently; with no dobby running, board writes and run commits stay unpushed and nothing says why
    fix: "In starter.start in internal/runpusher/start.go, when s.tented() is true, log once at Info, through logger, that the pusher is left to the dobby's tick because this process runs inside a tent, naming the target's ledger key. Do the same in SpawnSync in internal/boardengine/spawn.go: split tenting.Inside() out of the skip condition into its own branch that logs before it returns nil. Return values stay as they are."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/hubgeom/areaboot_linux_test.go:42
    summary: Tests that expect a spawn or a non-tent refusal do not clear tenting.InsideEnv, so they fail in a test binary that inherits LYM_TENTED=1; gateEnv keeps the mark, and only tenter's env policy, which this repository does not hold, keeps it from tier runs
    fix: "Add t.Setenv(tenting.InsideEnv, \"\") at the start of TestSwitchOnWithoutAreaFileRefusesBootAndSpawn in internal/hubgeom/areaboot_linux_test.go. Add it too in the spawning rows (RegistersUnderTheHubOwner and UnwritableRecordDirStillSpawns) of TestSpawnSync_RegistersUnderTheHubOwner in internal/boardengine/spawn_linux_test.go, at the top of the subtest before the skipEnv branch. Both tests already use t.Setenv and are not parallel. Unverified: whether the hub's tenter policy keeps LYM_TENTED, since no _tenter policy is readable from this worktree."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/doc.go:9
    summary: Package and overview docs still describe the creel daemon start and the gate call's background farm start as unconditional, with no word that a process inside a tent starts neither
    fix: "In internal/creelcli/doc.go, after the line saying the first verb of a hub starts its daemon detached, add one line saying a process inside a tent starts none and is refused with the way forward. Make the same addition in docs/overview.md at the matching creel daemon sentence (near line 1087), and at the sentence on the gate call running `lym gate farm start` in the background (near line 1211)."
---

### [MEDIUM] The farm refusal names a way forward that starts no farm

**Location:** `internal/hubgeom/areaboot.go#RefuseHubDaemonInTent`, reached from `internal/gatecli/pair.go:161`, `:514` and `internal/gatecli/farmssh.go:487`, `:544`.

**Issue:** `RefuseHubDaemonInTent` always ends with "way forward: run `lym beam start` from a host shell outside any tent".
That holds for the creel daemon and the dobby.
For the farm listener and the farm start it does not: only `gatecli` starts a listener (`startFarmListener`, through `ensureFarmListener` and `runFarmPair`), and no `beamcli` or `dobbyengine` path starts one.
An agent that follows the refusal runs `lym beam start` and still has no listener.
The goal asks for a way forward naming `lym beam start`.
For the farm sites that step does not start the daemon, so the refusal misleads.
`PATTERN-refusal-way-forward` covers webster, shed and loom refusals, not gate refusals, so this is not a constraint violation, and it is MEDIUM rather than BLOCKING.

### [MEDIUM] The fabric commit's pusher still starts inside a tent

**Location:** `internal/fabricengine/spawn.go#SpawnDetachedPush`

**Issue:** The goal's list names "the run pusher", and its Idea says a verb inside a tent never starts a hub daemon itself.
`SpawnDetachedPush` starts the same `loom pusher` process on every fabric commit (`internal/fabricengine/commit.go:135`), guarded only by `FABRIC_SKIP_GIT`, `FABRIC_SKIP_PUSH` and test mode.
A tented agent's committing verb therefore still starts a pusher inside the tent, which ends with the session.
The change description excludes it as a follow-up, but no ruling or `Added after Discussion` entry licenses that exclusion.

### [MEDIUM] The merge-danger blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:58`

**Issue:** "shuttle" covers only the session launch mark.
Inside a tent, the diff also changes the gate's farm starts, the creel daemon start, the dobby start and the board and run pushers.
It also changes the PATTERN rule that governs all of them.
The two-way door holds: no record format, config meaning or outward push changes.

### [LOW] The background farm start refuses even when no start is due

**Location:** `internal/gatecli/farmssh.go:544`

**Issue:** The focus asked whether `startFarmInBackground`'s new refusal fires only when a start would have happened.
It does not.
The refusal runs before `readListener` and `farmcore.StartDue`.
So a tented gate call with a live listener and a connected farm returns an error, and `run.go:228-229` logs "cannot start the farm's server over SSH" on every call.
Nothing would have started.
The commit message's "the call warns and goes on" is true, but the warning is noise in the common case.

### [LOW] Skipped pushers are skipped silently

**Location:** `internal/runpusher/start.go:172`, with `internal/boardengine/spawn.go:31`.

**Issue:** The dobby's tick does restart the prime, board and landing targets and the beam pairs (`internal/beamcli/dobbydeps.go#restartHubPushers`), so the reliance holds while a dobby runs.
With none running, such as an operator's tented `lym claude` session with no beam up, a board write or a run commit leaves its push owed.
No log line says why: `SpawnSync` returns nil and `start` returns false with nothing written.

### [LOW] Spawn-expecting tests do not clear the tent mark

**Location:** `internal/hubgeom/areaboot_linux_test.go:42`, with `internal/boardengine/spawn_linux_test.go`.

**Issue:** `gateEnv` (`internal/gatecli/run.go:965-972`) keeps `LYM_TENTED` in the gate call's environment.
Tier commands under tenter re-set only the variables they list (`internal/gaterun/child_unix.go:40`, `internal/gateslot/pool.go#HolderVars`), so the commit's claim that gate tiers are not marked rests on tenter's env policy.
If that policy keeps the mark, three subtests fail:
- `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` gets the tent refusal instead of `lym area init`;
- the `RegistersUnderTheHubOwner` and `UnwritableRecordDirStillSpawns` rows of `TestSpawnSync_RegistersUnderTheHubOwner` find no record.

`TestRefuseHubDaemonInTent` clears the mark itself, and these tests should too.

### [LOW] Docs still describe the daemon starts as unconditional

**Location:** `internal/creelcli/doc.go:9`, with `docs/overview.md` near lines 1087 and 1211.

**Issue:** These docs describe the creel daemon start and the gate call's background farm start without the new tent refusal.
`hubgeom/doc.go`, `runpusher/doc.go` and the PATTERN background were updated; these were not.

## Rejected

- The code-affected-set lens's MEDIUM: a tmux server started from a tented session carries `LYM_TENTED` into later, unconfined panes. A server started from inside a tent inherits the tent's confinement, so its panes run inside the tent too and the mark is true there. A server that is already running hands new panes its own environment, not the client's. The mark therefore never reaches an unconfined pane through reed.
- The code-affected-set lens's BLOCKING severity for the farm way forward: `PATTERN-refusal-way-forward` covers webster, shed and loom refusals, and a gate refusal is none of them. The defect is kept as F1 at MEDIUM.
- The code-scope lens's LOW finding that the pushers neither ask nor fail: the goal's "asks an unconfined lym process, such as the dobby" is met by the dobby's tick, which restarts every hub target. What remains is that the skip is silent, which F5 holds.

## Focus departures

- "Spawn enumeration: walk every non-test caller of `proc.Detach` and `proc.DetachBreakaway` (and any detached start that bypasses them), and settle for each whether a tented agent's lym verb can reach it and whether what it starts is a hub daemon the goal covers."
  I listed every non-test caller and settled only the fabric detached push (F2), the tmux server (rejected above) and the five spawns the diff changes.
  I did not settle one by one whether a tented verb reaches the Slack relay, the board server, the orch, drift, loopkeeper, batten, fronttask or areacli starts.
  The goal names five spawns, and the fabric push is the one that is plainly the same daemon kind.
- "Way forward and refusal sites: for each of the creel daemon, dobby, farm listener and farm start, check that `lym beam start` from a host shell actually starts that daemon."
  For the creel daemon I found only an indirect start: the dobby's creel client spawns the daemon on first use (`internal/creelcli/goclient.go:97`, `internal/beamcli/dobbycreel.go`).
  I found no start of it by `lym beam start` itself, and judged that sufficient rather than a finding.
