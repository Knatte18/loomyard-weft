---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gitexec/hostgate.go#awaitHost
    summary: "The machine-wide host wait blocks every synchronous git network call, including those inside verbs an agent blocks on, for up to a constant 30 minutes, against PATTERN-daemon-wakeups' keep-warm cap rule"
    fix: "In internal/gitexec, give the host wait a cap for processes an agent blocks on. Add an installable cap seam in gitexec, as pauserecord installs its network gate, that the lym root pre-run sets from `shuttleengines.KeepWarm(dirs, strand)` for the calling strand's role; detached pushers, the dobby and other daemons install none and keep the uncapped wait. Give `hostwait.Gate.Wait` a max duration. When the standing wait outlasts the cap, `runCoreWithin` returns without running git, with a `*GitError` whose Timeout is set, so `IsTransportFailure` reads it as owed, and it skips `noteHostOutcome` for that call so the refusal to wait does not lengthen the wait. Then add the host wait to the waits listed in pattern/PATTERN-daemon-wakeups.md, naming its cap. Unverified: where the root pre-run that installs pauserecord's gate lives, the fields of `shuttleengines.KeepWarmAnswer`, and whether a task session's process can resolve its strand there."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go:509
    summary: "An attempt a push-now mark wakes returns from `awaitDue` before `nextDue`, so a landing's push, which always sets that mark, marks no milestone and starts no hub-wide round, while runpusher/doc.go, PATTERN-pair-remote, PATTERN.md and the change description say the board's and the landing target's pushes mark one"
    fix: "In `awaitDue` (internal/runpusher/run.go), in the `entry.PushNow` branch, after clearing the mark call `pushledger.MarkMilestone(deps.HubPath, now)` when `deps.Key` is `pushledger.BoardKey` or `pushledger.LandingKey`, or when `entry.Landings` is not empty (a parent pair target that a landing in `loomcli/landingdeps.go` `landLocally` marked). Return its error. The writers of the mark are `battencli/land.go` `PushLanded`, `loomcli/pusher.go` `markPushNow` and `runpusher.MarkMilestone`; the last already marks a milestone itself, so the added mark is a no-op there. The synchronous board owner write still marks none: either have it mark a milestone (site not verified, the board owner write's push in boardengine) or narrow the wording in runpusher/doc.go, pattern/PATTERN-pair-remote.md and the change description to the board pusher's attempts."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gitexec/gitexec.go:262
    summary: "The host wait sleeps after `pauserecord.Network` has written the call's in-flight marker, so for up to 30 minutes the orch's pause watcher (`orchNetworkOperationInFlight`) and the tender's pause and resume reports read a sleeping call as a network operation in flight"
    fix: "In `runCoreWithin` (internal/gitexec/gitexec.go), call `remoteHost` and `awaitHost` before `pauserecord.Network(subcommand(args))`, so the call waits out the host first and only then passes the pause gate and marks itself in flight; keep `started := time.Now()` after both waits and before `runRemote`. Update the `runCoreWithin` doc comment and the gitexec doc.go Host wait section, which say the host wait comes once no pause holds the call, to the new order."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hostwait/hostwait.go#NoteNetworkFailure
    summary: "A host-wait record that fails to decode never heals. `Wait` errors and goes ahead, `NoteNetworkFailure` aborts in `state.UpdateJSON` before mutate, and `NoteSuccess` fails its read, so that host's machine-wide wait stays off for good"
    fix: "In internal/hostwait/hostwait.go, when `state.UpdateJSON` in `NoteNetworkFailure` returns an error that `errors.Is(err, state.ErrDecode)`, overwrite the record with `state.WriteJSON(path, path+lockSuffix, afterNetworkFailure(Record{}, started, g.Now()))`. In `NoteSuccess`, when the read fails with `state.ErrDecode`, write `Record{}` with `state.WriteJSON` instead of returning the error. Log the replacement at Warn. Add a row to `TestGate_TheWaitGrowsOnFurtherFailuresAndASuccessClearsIt` that writes a malformed file at the host's record path and checks that a noted failure then makes `Wait` wait 2 minutes."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/runpusher/start.go#StartMilestone
    summary: "The record asks for a test of a row's end triggering a round, but no test calls `StartMilestone` or the transition commit seams that call it. `TestRun` calls `runpusher.MarkMilestone` directly, so a seam reverted to `Start` passes every test"
    fix: "Add a test at the transition commit seam's level that drives `runpusher.StartMilestone` for a target with FABRIC_SKIP_GIT and FABRIC_SKIP_PUSH unset, and assert that `pushledger.LastMilestone` moved to the mark and that the target's entry carries `PushNow`. Alternatively assert the same through the `StartPush` field `battenCommitStatusDeps` or `loomCommitStatusDeps` builds. Unverified: whether a runpusher start test can reach `StartMilestone` without `spawnPusher` starting a process. Under go test `spawnPusher` returns an error, which the test would then accept as the start's result."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius `pushes` names less than the diff can break. Every git network call on the machine (fetch, pull, clone, ls-remote and push, synchronous callers included) now waits out the host wait"
    fix: "In _lym/landing/summary.md, under `## Merge danger`, change the line `**Blast radius:** pushes` to `**Blast radius:** network`."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-tests
    location: internal/gitexec/hostgate.go#remoteHost
    summary: "No test drives gitexec's host gate. The host read from a remote name or the default origin, the hold before a remote subcommand, and a refusal leaving the wait are untested. The record's test of another hub's push being held stops at `hostwait.Gate`"
    fix: "Add a tier-0 table test in internal/gitexec (package gitexec_test through an export_test.go seam) over `remoteHost`/`repositoryArg` argument shapes: `push origin ref`, bare `fetch`, `clone --depth 1 -- url dest`, `ls-remote --heads url`. Add a row driving `noteHostOutcome` with a rejected-push stderr (wait unchanged) and a connection-reset stderr (wait started) against a `hostwait.Gate` over a temp directory. Unverified: that gitexec's tests may build such a gate without touching the per-user state directory."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hostwait/hostwait_test.go:586
    summary: "The wait rows take their expected values from the package's own constants and the doubling formula, so a wrong `FirstWait` or `LongestWait` still passes"
    fix: "In internal/hostwait/hostwait_test.go, replace `hostwait.FirstWait` with `2 * time.Minute`, `2 * hostwait.FirstWait` with `4 * time.Minute` and `hostwait.LongestWait` with `30 * time.Minute` in the expected values of `TestGate_ANetworkFailureHoldsAnotherHubsCallToTheHostUntilTheWaitEnds` and `TestGate_TheWaitGrowsOnFurtherFailuresAndASuccessClearsIt`."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/gitexec.go:266
    summary: "`started` is taken after `awaitHost` has read the wait. A failure another process notes in that gap gets a `Since` before this call's `started`, so this call's later failure doubles the wait though it was already in flight"
    fix: "Have `awaitHost` (internal/gitexec/hostgate.go) return the time of its last read of the record, from `Gate.Wait`, and pass that to `noteHostOutcome` as `started` in place of the `time.Now()` taken in `runCoreWithin`."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/hostgate.go:26
    summary: "`valueOptions` treats `-u` as taking a value, which holds only for clone. For push (`--set-upstream`) and fetch it takes none, so `git push -u origin b` reads `b` as the repository and runs ungated"
    fix: "In internal/gitexec/hostgate.go, drop `-u` from `valueOptions`, and in `repositoryArg` skip the next argument after `-u` only when the subcommand at `subcommandAt(args)` is `clone`."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/start.go:115
    summary: "When `MarkMilestone`'s ledger write fails, `StartMilestone` returns before `s.start`, so the transition starts no pusher, where plain `Start` started one"
    fix: "In `StartMilestone` (internal/runpusher/start.go), when `MarkMilestone` fails, log it at Warn and still call `s.start(t, false)`, returning the mark's error joined with the start's error through `errors.Join`."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/hostgate.go#configuredURL
    summary: "`configuredURL` reads only `remote.<name>.url`, so a push to a remote with a `pushurl`, or whose URL an `insteadOf` rule rewrites, is gated and recorded against the wrong host"
    fix: "In `configuredURL` (internal/gitexec/hostgate.go), run `git remote get-url <name>`, adding `--push` when the subcommand is `push`, in place of `git config --get remote.<name>.url`. `git remote get-url` applies `pushurl` and the `insteadOf` and `pushInsteadOf` rewrites. Pass the subcommand in from `remoteHost`."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/template.yaml:5
    summary: "The `push_interval_s` comment still reads as the push cadence, now only the least spacing. The `push_ceiling_s` comment says it bounds a retry of a network call, which the host wait now outlasts"
    fix: "In internal/fabricengine/template.yaml, reword the `push_interval_s` comment to the least seconds between two pushes of one branch lym owns, and the `push_ceiling_s` comment to the most seconds the interval of a refused or otherwise owed push grows to, dropping the network-call retry clause."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/pusher.go:57
    summary: "With the push-rounds sentence removed, the help text's `--round-window` sentence has no antecedent for its `they` and `there`"
    fix: "In the pusher command's help text in internal/loomcli/pusher.go, rewrite the `--round-window` sentence as: With --round-window, which every start of a detached pusher passes, each push waits a few seconds at its repository's push round for the round's other pushes."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md:127
    summary: "The pusher bullet counts the max age from when the work became owed, while `nextDue` counts it from the later of that and the last attempt"
    fix: "In pattern/PATTERN-daemon-wakeups.md, change `at most `fabric.push_max_age_min` from when its work became owed` to `at most `fabric.push_max_age_min` from when its work became owed or from its last attempt, whichever is later`."
---

### [BLOCKING] The host wait blocks agent-facing calls past the keep-warm cap

**Location:** `internal/gitexec/hostgate.go#awaitHost`, with `internal/hostwait/hostwait.go#Wait`

**Issue:** `PATTERN-daemon-wakeups` rules that a wait an agent blocks on takes its cap from the keep-warm resolver, never a constant.
The host wait sleeps until the standing wait ends, up to `LongestWait` (30 minutes), and loops while other processes lengthen it.
It runs inside every synchronous git network call, including those in verbs an agent blocks on.
The goal asks that every git network call to the host waits; the constraint binds over it, so the cap applies to agent-facing callers.
The change description names the blocking of synchronous callers as a choice, so this is no oversight but a constraint the design left out.

### [MEDIUM] A push-now attempt marks no milestone

**Location:** `internal/runpusher/run.go:509`

**Issue:** `awaitDue` returns on `entry.PushNow` before `nextDue`, and only `nextDue` reports that an attempt marks a milestone.
`PushLanded` and `landLocally` always set the mark, so a landing's push never starts the hub-wide round.
The docs, the PATTERN entry and the change description claim the board's and the landing target's pushes mark one.
Three lenses raised this; they are merged here.

### [MEDIUM] The host wait sleeps inside the pause gate's in-flight mark

**Location:** `internal/gitexec/gitexec.go:262`

**Issue:** `pauserecord.Network` writes the call's in-flight marker before it returns, and `awaitHost` sleeps after it.
`orchengine/pause.go` `orchNetworkOperationInFlight` and the tender's pause and resume reports read that marker as a network operation in flight.
A call sleeping out a 30-minute host wait therefore reads as in flight the whole time.

### [MEDIUM] A corrupt host-wait record disables the wait for good

**Location:** `internal/hostwait/hostwait.go#NoteNetworkFailure`

**Issue:** `state.UpdateJSON` aborts on a decode error before mutate, and `NoteSuccess` returns on its failed read.
No path rewrites the file, so the host's wait never starts again on that machine.
The focus directive asked for safe corrupt-file handling.

### [MEDIUM] No test drives the row end into a milestone

**Location:** `internal/runpusher/start.go#StartMilestone`

**Issue:** The record asks for a test showing a row's end triggering a round.
`AMilestoneMarkedForAnotherTargetEndsTheWait` starts at `runpusher.MarkMilestone`, below the transition commit seams.
The seams' switch from `Start` to `StartMilestone` is held by no test.

### [MEDIUM] The blast radius names only pushes

**Location:** `_lym/landing/summary.md`

**Issue:** The diff gates fetch, pull, clone and ls-remote as well as push, machine-wide and for synchronous callers.
A blast radius of `pushes` names less than that.
The `two-way` door holds: the new `milestone.json` and host-wait records are inert to an older binary.

### [LOW] gitexec's host gate is untested

**Location:** `internal/gitexec/hostgate.go#remoteHost`

**Issue:** `TestGate_ANetworkFailureHoldsAnotherHubsCallToTheHostUntilTheWaitEnds` models two hubs at the `hostwait.Gate` level, which meets the record's test point.
The wiring that makes a real call wait, and the refusal-versus-network split in `noteHostOutcome`, have no test.

### [LOW] Wait expectations come from the code's own constants

**Location:** `internal/hostwait/hostwait_test.go:586`

**Issue:** The rows assert `hostwait.FirstWait`, `2 * hostwait.FirstWait` and `hostwait.LongestWait`, so a wrong constant passes.

### [LOW] `started` is taken after the wait's read

**Location:** `internal/gitexec/gitexec.go:266`

**Issue:** A failure noted by another process between `awaitHost`'s read and `started` is not seen as already counting this call, so the wait doubles once too often.

### [LOW] `-u` is read as taking a value for push and fetch

**Location:** `internal/gitexec/hostgate.go:26`

**Issue:** `git push -u origin b` reads `b` as the repository and runs ungated; no production call passes `-u` today.

### [LOW] A failed milestone mark starts no pusher

**Location:** `internal/runpusher/start.go:115`

**Issue:** `StartMilestone` returns on `MarkMilestone`'s error before `s.start`, so the commit seam's pusher waits for the dobby's next tick.

### [LOW] The remote's push URL and URL rewrites are ignored

**Location:** `internal/gitexec/hostgate.go#configuredURL`

**Issue:** `git config --get remote.<name>.url` ignores `pushurl`, `insteadOf` and `pushInsteadOf`, so the wait can land on the wrong host.

### [LOW] Template comments describe the old timing

**Location:** `internal/fabricengine/template.yaml:5`

**Issue:** `push_interval_s` reads as a cadence and `push_ceiling_s` as the bound on a network call's retry; neither holds now.

### [LOW] The `--round-window` help sentence lost its antecedent

**Location:** `internal/loomcli/pusher.go:57`

**Issue:** The removed push-rounds sentence was the referent of `they` and `there`.

### [LOW] The daemon-wakeups bullet names the wrong max-age basis

**Location:** `pattern/PATTERN-daemon-wakeups.md:127`

**Issue:** `nextDue` counts the max age from the later of the first-owed time and the last attempt; the bullet names only the first.

## Rejected

- code-tests finding 2, no test of the board and landing targets going out at once: a regression delays a push by at most the max age and loses no data, so under the rubric's test-economy rule a missing test for that case is no finding.
- code-scope findings 2 and 3 are merged into F5 and F7, which carry the same gaps.
- code-affected-set F1 and code-scope finding 1 are merged into F2, the same defect.
