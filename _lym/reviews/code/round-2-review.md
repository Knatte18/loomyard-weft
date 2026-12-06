---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "No commit of the range touches internal/areacli/guard.go's exemption or internal/configcli; `lym config area` from a host shell still reaches newHubCommit's CommitWritten and Push in the Bolt checkout. Carried as design, since the parent ruled it in scope."
  - id: F2
    status: resolved
    answer: "The subtest now reads areaengine.BeamStartOutput(hub, filepath.Base(prime)) and requires its last line in the relayed output. No earlier TestArea subtest runs a beam start in the prime, so a host-side fallthrough leaves no such file and the t.Fatalf fires."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: open
    answer: "The overlap while a start runs is now refused, but the shared per-worktree file stays: once the first start ends, a second start can truncate the file before the first host's next look, which is up to four seconds later."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/areacli/guard.go:41
    summary: "Exempting every form of `lym config area` lets a host process write the Bolt checkout and run git commit and push there through internal/configcli/hubwide.go's newHubCommit, in a checkout whose git directory agents inside the area write, so a planted hook or core config runs outside the area."
    fix: "Keep the `{path: configCommandName, firstArg: areaengine.ConfigModule}` entry in exemptInvocations, and give the host shell its own path in areacli, the way beamcli calls areacli.BeamStartFromHost. Add an exported areacli function, for example `ConfigAreaFromHost(ctx, out, setPairs []string, otherFlags bool) (exitCode int, ran bool, err error)` in a new internal/areacli/configarea.go. It answers ran=false off Linux, inside the area of that hub, and where findAreaHub finds no area hub for canonicalCwd, exactly as BeamStartFromHost's opening does. Over an area hub from outside, it accepts only a single `--set enabled=true` or `--set enabled=false`, with no --unset, --layer, --print, editor or reconcile. It rewrites `configengine.ConfigFile(fabriclayout.BoltDir(hubPath), areaengine.ConfigModule)` through areaengine.OpenBeneath(hubPath, <that path relative to hubPath>, os.O_WRONLY|os.O_CREATE|os.O_TRUNC|syscall.O_NONBLOCK, 0o644), runs no git, and reports that the next board sync commits the file. It refuses every other form with a way forward that names `lym config area --set enabled=<value>` from a host shell or the full verb from a pane. Call it from the RunE of configcli.Command in internal/configcli/configcli.go before runResolved, when args[0] is areaengine.ConfigModule, and return at once when ran is true. Extend TestAreaCLI's `TheSwitchAloneIsSetFromAHostShellOverAStoppedAreaHub` with one refusal of `config area --layer local --set enabled=false`, and assert that the Bolt checkout's HEAD did not move after the accepted set. Unverified: how to rewrite the one key while keeping any other line of the area module's board file, since areaengine's ConfigTemplate was not read; and whether a board sync inside the area commits an uncommitted area.yaml, which reportHubWrite's text in internal/configcli/hubwide.go:442 claims for a failed commit but whose sync code was not read."
  - id: F5
    carries: F5
    severity: LOW
    class: design
    location: internal/areaengine/supervisor.go:211
    summary: "Every beam start in a worktree still writes the one file BeamStartOutput names for that worktree, so a start that follows a finished one truncates the file before the first host reads it, and that host relays the other run's envelope or finds none."
    fix: "Give each start its own output file. In internal/areaengine/file.go, change BeamStartOutput to take a run id as well, as in `BeamStartOutput(hubRoot, worktreeName string, run uint64) string`, naming `beam-start-<worktree>-<run>.json`. In supervisor.beamStart, take the next value of a counter field on supervisor under beamStartsMu, name the file with it, and answer its path relative to the hub root in a new Answer field `Output string` with the JSON key `output`. In internal/areacli/beamstart.go's beamStartInArea, relay `filepath.Join(hubPath, answer.Output)` instead of recomputing the name; relayEnvelope's OpenRegularBeneath keeps that read under the hub. Update the TestArea subtest in internal/areacli/area_test.go to find the file by globbing `beam-start-<prime name>-*.json` under areaengine.HubAreaDir(hub). Unverified: how the supervisor should remove a finished run's file, since a removal under an agent-written directory needs a no-follow unlink that this review did not find in areaengine."
---

### [BLOCKING] `lym config area` from a host shell still runs git in the Bolt checkout

**Location:** `internal/areacli/guard.go:41`

**Issue:**
The exemption `{path: configCommandName, firstArg: areaengine.ConfigModule}` lets every form of `lym config area` run from a host shell over an area hub.
The exemption also skips `lymcwd.InstallHubGuard` in `cmd/lym/main.go:258`.
The area module is hub-wide (`internal/configreg/configreg.go:161`), so a `--set` or an editor save goes through `setHubWide` or `editHubWide`, and from there through `newHubCommit` in `internal/configcli/hubwide.go:163`.
That runs `fabricengine.NewBolt(boardDir).CommitWritten` and `bolt.Push` as a host process, outside the area.
`internal/areacli/doc.go` says a narrowed task session keeps the Bolt checkout and its git directory.
An agent can therefore plant a hook or a `core.hooksPath` or `core.fsmonitor` setting there, and the host commit runs it with none of the area's confinement.
No commit in this round changes the exemption or the config path, so the hole this focus entry asks about is still open.
The record asks for the switch to be settable while the hub is stopped; it does not ask for host-side git, so a write that runs no git meets the record.

### [LOW] A follow-on beam start can still overwrite the output file before the first host reads it

**Location:** `internal/areaengine/supervisor.go:211`

**Issue:**
The round-1 fix refuses a second start while the first one's pid runs, comparing its start time.
The output path is still one file per worktree, and the launcher opens it with `O_TRUNC`.
`awaitProcessEnd` looks at the pid at intervals of up to `beamStartMaxPoll`, four seconds.
Between the first run's end and the host's next look, a new `beam-start` for that worktree passes the `isRunning` check and truncates the file.
That request can come from another host shell or from any process inside the area, since `beamStart` ignores its peer.
The first host then relays the second run's envelope, or reports that the start left no envelope.

## Focus notes

- `internal/areacli/guard.go` and `internal/configcli/hubwide.go`: the diff leaves the path open; see F1.
- `ABeamStartFromAHostShellRelaysTheRunInsideTheArea`: it would fail.
  With ran=false the host start refuses `no-such-beam` with a non-zero code, but no earlier subtest of `TestArea` runs a beam start in the prime, so `os.ReadFile(areaengine.BeamStartOutput(hub, filepath.Base(prime)))` fails and `t.Fatalf` stops the subtest.
- Two starts in one worktree: while a start runs, a second one is refused, so only one run writes the file at a time.
  The handoff after the first run ends is still racy; see F5.
  The deadline: `bootAnswerTimeout` is three minutes, and the supervisor's longest wait in `beamStart` is one `Launcher.Start` held behind another caller's waiting request, bounded by `launcherCallTimeout` of two minutes, plus its own call, which answers at once.
  Several queued `beam-start` requests serialised on `beamStartsMu`, each behind a waiting boot, could in principle exceed three minutes.
  This round raises new findings only at BLOCKING, and this is not one, so it is noted here only.
