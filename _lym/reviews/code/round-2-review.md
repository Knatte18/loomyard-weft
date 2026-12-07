---
verdict: APPROVED
findings:
  - id: F1
    carries: F6
    severity: MEDIUM
    class: design
    location: internal/runpusher/targetreads.go:118
    summary: The ruling on F6 chose to build the rescue for beam pairs, but TargetRefused still reads a beam pair's not_fast_forward, rewound and gone refusals, so one such refusal ends a beam's pusher and holds every start; parentPushState (internal/loomcli/landingdeps.go:1260) was not moved to the full refusal set either
    fix: "In `TargetRefused` (internal/runpusher/targetreads.go:118), drop the `!beamPair(t)` condition so every pair reads `fabricengine.PairRefusalStands(t.Location)`, and rewrite its doc comment's last two lines to say every pair, beam pairs included, reads no refusal of those classes. In `parentPushState` (internal/loomcli/landingdeps.go:1249-1265), keep `runpusher.TargetRefused(parent)` for a parent of kind `runpusher.KindLanding`, and for a pair parent (`parent.Pair`) read `fabricengine.RefusedPushStands(parent.Location)` instead, so a landing still sees a refusal of every class. In internal/runpusher/newdeps_conditions_integration_test.go, change the row `ANotFastForwardRefusalStopsABeamPair` to want no stop (empty reason) and rename it to say the refusal holds no beam pair. Remove the beam carve-out from the docs: the clause `, bar a beam pair's, whose branch its runs land on` in pattern/PATTERN-pair-remote.md, the words `that carries no beam` in internal/runpusher/doc.go and internal/runpusher/start.go's `Start` doc where they qualify the pair, and in _lym/landing/summary.md the `, bar a beam pair's` clause and the design decision `A beam pair keeps its refusals`. Unverified: that no test of the landing's parent read pins a beam parent's not_fast_forward refusal through TargetRefused; I did not read the tests of landingdeps.go."
  - id: F2
    carries: F7
    severity: MEDIUM
    class: design
    location: internal/loomcli/prepush.go:315
    summary: The ruling on F7 chose that a non-pusher check whose verdict names sides to rescue stops its push without pausing the run, but guard still pauses the run on a diverged, rewound, rewritten, gone or origin-ended branch for the pull request record's push and PR-Review's task push
    fix: "In `guard` (internal/loomcli/prepush.go:312-324), after the `if c.rescue != nil` branch, add: when `len(verdict.rescue) > 0`, post `fmt.Sprintf(\"%s: stopped before its push: %s\", c.slug, verdict.reason)` and return `pushStop{reason: verdict.reason}` without calling `c.pause()`. Both callers already read errPushStopped as a stop (internal/loomcli/landingdeps.go:649 and :661 keep the record local; PR-Review's PushTask at landingdeps.go:580 returns it as the push's error), and the pair's pusher, which this stop does not hold, rescues both tips. Update `guard`'s doc comment (prepush.go:264-267) to say an entry origin ended, or one with an own branch origin moved past, rewound, rewrote or no longer has, stops the push as stopped, not paused. Update internal/loomcli/doc.go:303-305 the same way, and in pattern/PATTERN-owner-machine.md replace `The other checks pause on either stop, naming what moved.` with text saying the other checks stop their push on either stop without pausing the run. In _lym/landing/summary.md, replace the design decision `Only the pusher's check rescues.` and its follow-on lines with the ruled behaviour. In TestPrePushCheckGuard (internal/loomcli/prepush_test.go), change each non-pusher row whose report holds an ended entry with landed false, or an own branch in state diverged, rewound, rewritten or gone, to want no `pause` call and a `stopped before its push` notice; add one such non-pusher diverged row if none exists. Unverified: which existing rows those are, since I read only the rows the diff adds."
  - id: F3
    carries: F8
    severity: MEDIUM
    class: consistency
    location: internal/loomcli/pusher.go:131
    summary: The ruling on F8 kept the exemption and asked that the exemption's doc comment and the change description's design decisions name the hibernate trade-off; neither does
    fix: "In the doc comment of `exemptPusherFromPauseGate` (internal/loomcli/pusher.go:131-132), add a line saying a hibernate's pause of the hub holds no such pusher either: a push in flight is marked, so hibernate waits it out, and a push started between hibernate's confirmation and the suspend may be cut and is retried after wake. In _lym/landing/summary.md under `## Design decisions`, add a bullet saying the same, and that holding the pushers under the hibernate's entry was rejected because a wake with resume_on_wake false keeps that entry live and would hold pushes indefinitely."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: open
  - id: F7
    status: open
  - id: F8
    status: open
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
---

### [MEDIUM] A beam pair still holds its pusher on a refusal the rescue carries past

**Location:** internal/runpusher/targetreads.go:118

**Issue:** The record's ruling on F6, by the parent and by the arbiter, chose option (b): `TargetRefused` reads `fabricengine.PairRefusalStands` for every pair, and `parentPushState` reads a beam parent's full refusal set through `fabricengine.RefusedPushStands`.
At HEAD, `TargetRefused` still branches on `t.Pair && !beamPair(t)`, and `parentPushState` (internal/loomcli/landingdeps.go:1260) still calls `runpusher.TargetRefused(parent)` unchanged.
The test row `ANotFastForwardRefusalStopsABeamPair` pins the carve-out the ruling removes.
PATTERN-pair-remote's new bullet (`bar a beam pair's`) and the change description's design decision `A beam pair keeps its refusals` state the carve-out too.
A beam pair's own commits can therefore still reach origin neither on its branch nor on a rescue branch, against the operator decision that nothing stops sync.
Ruled in scope, so carried as design.

### [MEDIUM] A non-pusher check still pauses the run on a divergence

**Location:** internal/loomcli/prepush.go:315

**Issue:** The record's ruling on F7 chose option (b): in `guard`, a non-pusher check whose verdict names sides to rescue stops its push without pausing the run and posts the stop as stopped.
At HEAD, `guard` reaches `c.pause()` for every non-owned verdict when `c.rescue` is nil, so the pull request record's push and PR-Review's task push still pause the run on a diverged or origin-ended branch.
The change description's design decision `Only the pusher's check rescues` and PATTERN-owner-machine's `The other checks pause on either stop` describe the behaviour the ruling replaces.
Ruled in scope, so carried as design.

### [MEDIUM] The hibernate trade-off of the pause-gate exemption is not named

**Location:** internal/loomcli/pusher.go:131

**Issue:** The record's ruling on F8 kept every non-board pusher exempt from all hub pause entries, and asked that the change description's design decisions and the exemption's doc comment name the trade-off: a push started between hibernate's confirmation and the suspend may be cut and is retried after wake.
The doc comment of `exemptPusherFromPauseGate` speaks only of a pause of the hub holding no run's commits, and the change description's design decisions do not mention hibernate.
Ruled in scope, so carried, its class kept as consistency since it asks for wording alone.

## Focus answers

- Rescue of both sides (prepush.go `stopReason`, `pushPastStop`; run.go `attemptPush`):
  an ended entry whose parent lacks the work, and a stopped entry with an own branch in state rewound, rewritten, diverged or gone, both name code and records to rescue.
  `attemptPush` returns the `ErrRescueOwed` error before the pair push, and `recordAttempt` reads it as owed, so the pusher keeps the rescue branches current each interval while the target reads ahead.
  Both sides' commits reach origin, on rescue branches; the side origin could still take goes to a rescue branch rather than its own branch, which the change description states.
  Not a defect.
- Teardown lock (rescue.go `PushRescue`): it takes the slug's teardown lock shared with no wait, as a pair push outside a removal must.
  A lock not won returns an error wrapping `ErrRescueDeferred`; `pushPastStop` returns it as owed with no alarm, and the next attempt tries again, while a removal holding the lock archives the tips itself.
  Not a defect.
- Alarms and stale names: an opened rescue branch alarms once; a failing rescue alarms once per `reason+originHeads` key, reset when the check finds no stop; a deferred rescue alarms no one.
  `Rescues` is cleared by a landed push and by `settleLevelEntry`, so a later divergence opens a new branch.
  Two residual gaps fall below this incremental round's BLOCKING bar:
  a rescue branch kept across a change of origin's head posts no new alarm, since the alarm keys on opening a branch;
  and a ledger write that keeps failing opens a new rescue branch, with its alarm, on every attempt.
- Pause gate: `SetGateExemptAll` lets every non-board pusher's git calls pass every live entry, a Bolt hold included.
  The second pause read in `attemptPush` stops a push when a hold was placed while the guard ran; a hold placed after that read, or rescue pushes inside the guard, still pass the gate.
  F15's fix accepted that window, and a hibernate's hub pause is passed as the F8 ruling accepts.
- Tests: `TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush` rows catch a break of `TargetRefused` for non-beam pairs, and its beam row pins the carve-out F1 above removes.
  `TestRescueRunTips_KeepsOneRescueBranchUntilTheTipIsRewritten` catches a break of the keep-or-reopen logic and the ledger write.
  `TestExemptPusherFromPauseGate` pins the helper's kinds, a pair being `KindRecords`; no test catches removal of the helper's call in the verb's `RunE`, a gap below this round's bar.
