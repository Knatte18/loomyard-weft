---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: internal/areacli/guard.go:41
    summary: Exempting every form of `lym config area` from the guard lets a host process write files and run git commit and push in the Bolt checkout, which agents inside the area write.
    fix: "Choose one. (a) Build what is missing: keep the exemption, but give the host shell a path for `lym config area --set enabled=true|false` that runs no git and follows no link under the hub. For example, write the board file with `areaengine.OpenBeneath` and leave the commit to the next sync, which runs inside the area. Refuse every other form of `lym config area` from a host shell over an area hub, keeping the `firstArg` entry but checking in configcli that the invocation is a plain `--set` of `enabled` with no `--layer`, editor or reconcile. The route through `newHubCommit`/`fabricengine.NewBolt(...).CommitWritten` and `Push` in `internal/configcli/hubwide.go:163` must not run from outside the area. (b) Accept the gap as it stands: host-side git over an agent-written checkout, with no hook or config hardening in `internal/gitexec`. Unverified: whether the hub's Bolt git directory is writable by every area process or only by the narrowed sessions that keep it. The overview says a narrowed task session keeps the Bolt checkout and its git directory."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/areacli/area_test.go:1420
    summary: The new TestArea subtest asserts only "lym beam" and "no-such-beam", which a host-side fallthrough to beamcli's own start also prints, so it cannot catch a regression that runs the start on the host over an area hub.
    fix: "In `ABeamStartFromAHostShellRelaysTheRunInsideTheArea`, also assert that the file `areaengine.BeamStartOutput(<hub path>, <prime worktree name>)` exists after the call, and that its last line equals the envelope line the refusal printed. Only the inside run writes that file. Unverified: that the subtest fails once `BeamStartFromHost` answers ran=false over an area hub. The fixer checks this by breaking it locally and running the one test through `lym gate test` with the tier and package of TestArea."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/beamstart.go:102
    summary: The beam-start call keeps the default 30-second deadline, while the supervisor's beamStart can wait up to two minutes for the launcher mutex a concurrent waiting boot-session holds; the host then reports a dead supervisor while the start still launches unrelayed.
    fix: "In `beamStartInArea`, set `Timeout: bootAnswerTimeout` on the `areaengine.Request` it builds. `bootAnswerTimeout` is the 3-minute constant in `internal/areacli/start.go`, in the same package, and it already covers the launcher's two-minute deadline."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/cli.go:379
    summary: A slug together with --all over an area hub reaches the supervisor, which refuses it with a way forward naming the very command just refused, instead of beamcli's own refusal that the two are exclusive.
    fix: "In the start command's RunE in `internal/beamcli/cli.go`, refuse `all && slug != \"\"` with the existing exclusive-refusal text from `start` before calling `areacli.BeamStartFromHost`. Move that check out of `start` into the RunE so it is stated once."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areaengine/supervisor.go:196
    summary: Two host beam starts in one worktree share one output file, which each launch truncates, so one host can relay the other run's envelope or find none.
    fix: "In `supervisor.beamStart`, keep the pid of the live beam start per worktree name under a mutex, and refuse a second request for that worktree while that pid still runs. Check with `proc.IsRunning`. The refusal's way forward reads `way forward: wait for the running lym beam start to end, then run it again`."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: internal/hubgeom/areaboot.go:45
    summary: The unused-area-file warning fires on every ReedGeometry call, which many verbs and the dobby, watchdog and creel delivery paths make, so a hub with an area file and the switch off repeats it on stderr and in the log of every such call.
    fix: "Make `warnUnusedAreaFile` warn at most once per process, through a package-level `sync.Once` keyed per hub path or a `sync.Map` of hub paths already warned. The `docs/overview.md` sentence and the `hubgeom/doc.go` line stay true. Unverified: how often each daemon calls `ReedGeometry` per tick, since the call sites were read but not their loops."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubgeom/areaboot.go:137
    summary: The way forward of refuseBootWithoutAreaFile still names `lym area start` and `lym reed attach`, the two-verb route this change replaces with `lym beam start`.
    fix: "Change the way forward to \"way forward: run `lym area init`, then `lym beam start` and `lym reed attach`, from a host shell, or turn it off with `lym config %s --set %s=false` from the prime\"."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md:153
    summary: The background's list of unbounded waits has no line for the new host wait in internal/areacli/beamstart.go, which the diff added to the scan's file list.
    fix: "Add a bullet after the area supervisor's refresh check: \"the host's wait on a beam start inside the area in `internal/areacli/beamstart.go`: it looks whether the start's pid has ended from one second, doubling to four seconds while it runs; it spawns nothing,\"."
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/areacli/beamstart.go:135
    summary: The 1 MiB read cap keeps the start of the output file, so an output past the cap loses its last line and is reported as no envelope.
    fix: "In `relayEnvelope`, seek to `max(0, size-maxEnvelopeBytes)` from the file's `Stat` before reading, so the cap keeps the file's end."
---

### [BLOCKING] The `lym config area` exemption runs host-side git in the agent-written Bolt checkout

**Location:** `internal/areacli/guard.go:41`

**Issue:** The guard exempts `lym config` whenever its first argument is `area`.
That covers every form of the verb: `--set`, the editor, `--layer`, `--resolved` and `--print`.
It also installs no hub guard, since `cmd/lym/main.go:258` skips `InstallHubGuard` for an exempt command.
A hub-wide `--set` then runs `setHubWide` under `newHubCommit` (`internal/configcli/hubwide.go:163`).
That snapshots and writes the board file by plain path, then runs `git commit` and `git push` in the Bolt checkout through `fabricengine.NewBolt`.
`internal/gitexec` sets no hook path and no config override.
A hook or a config key that a process inside the area planted in the Bolt git directory therefore runs with the host's full rights.
That is the escape the guard exists to close: its own doc says only that another host program running git is not stopped, not lym itself.
The exemption applies while the area runs, too, not only while the hub is stopped.
The board entry asks for this exemption by name, so the choice between hardening the path and accepting the gap is the parent's.

### [MEDIUM] The relay test cannot tell the inside run from a host fallthrough

**Location:** `internal/areacli/area_test.go:1420`

**Issue:** `beam start` is exempt, so a host-side `start` runs with no hub guard when `BeamStartFromHost` answers ran=false.
It refuses `no-such-beam` with a message that also holds both asserted substrings.
The subtest's comment says the guard would name the hub server instead, which no longer holds once the verb is exempt.
A host-side run over an area hub reads and runs git over an agent-written hub, so this path is critical and needs a test that pins it.

### [LOW] The beam-start call can time out behind a waiting boot

**Location:** `internal/areacli/beamstart.go:102`

**Issue:** `client.Call` uses the 30-second `callTimeout` (`internal/areaengine/client.go:17`).
The supervisor's `beamStart` calls `Launcher.Start`, which takes the launcher mutex.
A concurrent `boot` holds that mutex across a waiting `boot-session` for up to `launcherCallTimeout`, two minutes.
The host then reports that the supervisor gave no answer and names a stop and a start, while the beam start still launches afterwards and nobody relays it.

### [LOW] A slug with `--all` gets a misleading refusal over an area hub

**Location:** `internal/beamcli/cli.go:379`

**Issue:** `BeamStartFromHost` sends both `Argument` and `Action: all`.
`beamStartArgv` refuses with "takes no action but \"all\"", and its way forward repeats `lym beam start [slug] [--all]`.
Without an area, `start` refuses the same input clearly, saying that a slug and `--all` are exclusive.

### [LOW] Concurrent starts in one worktree cross envelopes

**Location:** `internal/areaengine/supervisor.go:196`

**Issue:** `BeamStartOutput` names one file per worktree, and `startProcess` opens it with `O_TRUNC` for each launch.
A second host start truncates the first run's file, so either host may relay the other's envelope or report that none was left.

### [LOW] The unused-area-file warning repeats on every geometry call

**Location:** `internal/hubgeom/areaboot.go:45`

**Issue:** `areaBoot` runs inside `ReedGeometry`, which the board entry names as the place for the warning.
Many verbs and daemons call `ReedGeometry`: `battencli/dobbywire.go`, `reedcli/watchdog.go`, `creelcli/delivery.go` and `orchroute/live.go`.
`logger.Warn` reaches stderr at the default threshold, so a hub left with its default switch off and an area file prints the warning on every such call, in agents' tool output too.
One warning per process meets the entry and keeps the signal.

### [LOW] `refuseBootWithoutAreaFile` still names the two-verb start

**Location:** `internal/hubgeom/areaboot.go:137`

**Issue:** The diff reworded `refuseBootOutsideArea` to name `lym beam start`, but the sibling refusal for a hub whose switch is on without an area file still sends the operator to `lym area start` and `lym reed attach`.

### [LOW] The wakeups background misses the new wait

**Location:** `pattern/PATTERN-daemon-wakeups.md:153`

**Issue:** The background's "What counts" list names each unbounded wait the scan covers, `internal/areaengine/supervisor_linux.go` included.
The diff adds `internal/areacli/beamstart.go` to the scan in `cmd/lym/daemonwakeups_test.go` but adds no line to the background.

### [NIT] The read cap keeps the wrong end of the output

**Location:** `internal/areacli/beamstart.go:135`

**Issue:** `io.LimitReader` keeps the first 1 MiB, while the envelope is the file's last line.

## Rejected

- The area path drops `--no-prime-claim` (lens:code-correctness, MEDIUM). Its one caller, `lym machine start`, leaves an area hub alone with a notice (`internal/machinecli/start.go:237-246`), so its per-beam children never reach `BeamStartFromHost`. The summary also names the drop as a choice.
- No test pins `relayEnvelope`'s link refusal (lens:code-tests, LOW). A host read through a planted link loses no data and corrupts no record, so under the rubric's test-economy bullet this is a missing single-case test and no finding.
