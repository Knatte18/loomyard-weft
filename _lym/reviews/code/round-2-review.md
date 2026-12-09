---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: cmd/lym/main.go#installHostWaitLimit
    summary: A process an agent blocks on installs no host-wait cap when its cwd or worktree does not resolve, so its git network calls sleep out the machine's host wait unbounded, up to thirty minutes and longer while failures go on, against PATTERN-daemon-wakeups' keep-warm cap rule
    fix: "In `installHostWaitLimit` (cmd/lym/main.go), stop returning early when `lymcwd.CwdFrom` or `lymcwd.Resolve` fails. Keep the early return only for an empty strand, an internal command and a detached child. Install the `sync.OnceValue` limit in every other case. Inside it, take `fabricengine.ConfigDirs(location)` when the location resolved and `configengine.Dirs{}` otherwise, adding the import `github.com/Knatte18/loomyard/internal/configengine`, and pass the dirs to `shuttleengines.KeepWarm(dirs, strand)`. `KeepWarm` never errors and always answers a bounded `Cap`, `shuttleengine.DefaultAwaitCap` on its fallback, so every strand process gets a cap. Log a failed resolution at Debug with the fallback, as the existing fallback log does. Unverified: whether `shuttleengine.LoadConfig` over an empty `configengine.Dirs` answers the template's caps or the resolver's fallback; either answer is a bounded cap."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/gitexec/gitexec.go#runCoreWithin
    summary: After a pause held the call, `runCoreWithin` reads the host wait again while `pauserecord.Network` has already written the call's in-flight marker. A call asleep in that second wait is read as a network operation in flight by the orch's pause watcher (`orchNetworkOperationInFlight`) and the tender's reports, contrary to gitexec/doc.go and the change description. The second wait also gets a fresh keep-warm budget, so one agent-facing call can sleep up to twice its cap
    fix: "In `runCoreWithin` (internal/gitexec/gitexec.go), loop so that no host wait runs under the in-flight marker: call `awaitHost`, return its refusal if any, then call `pauserecord.Network(subcommand(args))`. When `held > 0`, call `done()` to drop the marker and go round again, so the next `awaitHost` runs unmarked and a pause that returns holds the call again. Leave the loop with `held == 0`, defer that iteration's `done`, then call `runRemote` and `noteHostOutcome`. To keep one call's host waiting within the cap, have `awaitHost` (internal/gitexec/hostgate.go) take the duration already waited in earlier iterations and return the new total, using the `waited` value `hostwait.Gate.Wait` already returns. It passes `Wait` a limit of the installed limit minus that total, so `Wait` refuses once the sum would pass the cap. Update the `runCoreWithin` doc comment and doc.go's Host wait section, which say a held call reads the wait again, to say the re-read runs before the call is marked in flight."
  - id: F3
    carries: F13
    severity: LOW
    class: consistency
    location: internal/fabricengine/template.yaml:5
    summary: The reworded `push_ceiling_s` comment says the key bounds only the interval of a refused or otherwise owed push. The key still caps the Go driver's wait before it re-steps a network failure (`NetworkWaitCeiling` from `timing.Ceiling` in internal/loomcli/drivewiring.go and internal/battencli/drive.go). The new doc comments of `PushCeilingKey` and `PushTiming.Ceiling` in internal/fabricengine/config.go drop that use the same way
    fix: "In internal/fabricengine/template.yaml, change the `push_ceiling_s` comment to: the most seconds the interval of a refused or otherwise owed push grows to, and the longest a driven run waits before it re-steps a network failure; a value below fabric.push_interval_s is raised to it; a machine key. In internal/fabricengine/config.go, add the same second use to the doc comment of `PushCeilingKey` and to the comment of the `Ceiling` field of `PushTiming`."
prior:
  - id: F1
    status: open
    answer: The cap is installed from the keep-warm resolver on the main path, and a refusal runs no git and notes nothing. A strand process whose cwd or worktree does not resolve still installs no cap; carried as F1 here.
  - id: F2
    status: resolved
    answer: "`awaitDue`'s push-now branch marks a milestone for the board, the landing target and an entry holding landings, matching runpusher/doc.go, PATTERN-pair-remote and the change description."
  - id: F3
    status: open
    answer: The first host wait now runs before the pause gate, but the re-read after a pause hold still sleeps under the in-flight marker; carried as F2 here.
  - id: F4
    status: resolved
    answer: Both `NoteNetworkFailure` and `NoteSuccess` replace a record that fails to decode. The rows `ACorruptRecordIsReplacedByTheNextFailure` and `ACorruptRecordIsClearedByASuccess` hold it.
  - id: F5
    status: resolved
    answer: "`TestStartMilestone` drives `StartMilestone` with pushes on and asserts the moved milestone and the target's `PushNow`, as the fix asked."
  - id: F6
    status: resolved
    answer: The blast radius reads network, which covers every git network call the host wait gates.
  - id: F7
    status: resolved
    answer: "`TestRemoteHost`, `TestNoteHostOutcome` and `TestRunGit_ACallWhoseHostWaitOutlastsTheLimitRunsNoGit` drive the gate."
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: "`awaitHost` returns `Gate.Wait`'s last read time, and `noteHostOutcome` takes it as the call's start."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
    answer: The fixer's reason holds; a started pusher is reported started, and a failed mark is logged.
  - id: F12
    status: resolved
  - id: F13
    status: open
    answer: The interval comment is right now, but the ceiling comment dropped a use the key still has; carried as F3 here.
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

### [BLOCKING] An agent-facing process with no resolvable worktree waits out the host wait uncapped

**Location:** `cmd/lym/main.go#installHostWaitLimit`

**Issue:** `installHostWaitLimit` returns without installing a limit when `lymcwd.CwdFrom` or `lymcwd.Resolve` fails.
The process still has a strand, so an agent blocks on it.
With no limit, `awaitHost` passes `Gate.Wait` a nil limit, and the call sleeps until the host's wait ends.
That is two to thirty minutes, and longer while other processes keep lengthening the wait.
PATTERN-daemon-wakeups' keep-warm rule says a wait an agent blocks on takes its cap from the keep-warm resolver, falling back to the resolver's own fallback, never no cap.
`shuttleengines.KeepWarm` already answers a bounded fallback cap when its config does not resolve, so the early return is the only gap.

### [MEDIUM] The host wait re-read after a pause runs under the in-flight marker and with a fresh cap

**Location:** `internal/gitexec/gitexec.go#runCoreWithin`

**Issue:** `pauserecord.Network` writes the in-flight marker on every return, a held call included (`return held, markInFlight(gate, op)` in internal/pauserecord/hold.go).
`runCoreWithin` calls `awaitHost` again when `held > 0`, after that marker is written, and may sleep there.
`orchNetworkOperationInFlight` in internal/orchengine/pause.go reads such a marker as the orch's network operation in flight, and the tender's pause reports list it too.
gitexec/doc.go says "A call asleep in the wait is therefore not marked in flight", and the change description's design decisions say the same, so the re-read path contradicts both.
The second `awaitHost` also calls `Gate.Wait` with the whole installed limit again, so an agent-facing call held by a pause can sleep up to twice its keep-warm cap in host waits.

### [LOW] The push ceiling's comments drop the driver's network re-step wait

**Location:** `internal/fabricengine/template.yaml:5`

**Issue:** Round 1's F13 asked to drop the network-call clause from `push_ceiling_s`, and the fix did.
But `timing.Ceiling` still feeds `NetworkWaitCeiling` in internal/loomcli/drivewiring.go:322 and internal/battencli/drive.go:297, which caps the Go driver's wait before it re-steps a network failure.
The template comment and the doc comments of `PushCeilingKey` and `PushTiming.Ceiling` now describe less than the key does, so an operator tuning it gets no word of its effect on driven runs.

## Focus verdicts

- Host wait cap: on the main path the cap comes from `shuttleengines.KeepWarm` for the strand's role, and internal commands and detached children install none.
  A refusal returns before `noteHostOutcome`, so it leaves the wait unchanged, and `TestRunGit_ACallWhoseHostWaitOutlastsTheLimitRunsNoGit` holds that.
  The unresolved-location gap is F1.
- Placement against the pause gate: the first wait is unmarked; the re-read after a hold is marked (F2).
- Corrupt record: both notes heal it, and the table rows hold it.
- Push-now milestone: `awaitDue` marks one for the board, the landing target and an entry holding landings, as runpusher/doc.go, PATTERN-pair-remote and the change description say.
- `StartMilestone`: a failed mark is logged and the pusher still starts; `TestStartMilestone` drives it to a moved milestone and a `PushNow` entry.
  The failed-mark branch has no test of its own, which is no finding.
- Host reading: `repositoryArg` skips value options and reads `-u` as a value only for clone.
  `configuredURL` uses `git remote get-url`, with `--push` for a push, which applies `pushurl` and the rewrites.
  The argument shapes lym passes to push, fetch, pull, clone and ls-remote all read their repository correctly.
- Blast radius: `network` covers every gated git network call.

## Notes outside this round's findings

These are below the incremental round's bar for a new finding, so they are recorded here only:

- The change description's Tests section places the argument-shape and refusal tests in `internal/gitexec/hostgate_test.go`; they live in `hostgate_integration_test.go`.
- Its design decisions say the remote-name lookup spawns `git config`; `configuredURL` spawns `git remote get-url`.
