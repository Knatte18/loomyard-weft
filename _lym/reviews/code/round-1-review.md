---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go:405
    summary: When one side of a pair diverges, the rescue covers that side alone and attemptPush returns before deps.Push, so the other side's commits reach neither origin's branch nor a rescue branch
    fix: "In `stopReason`'s `EntryStopped` case (internal/loomcli/prepush.go:405), when `movedPastSides(report)` names any side, set the verdict's `rescue` to both `fabriclayout.RepoCode` and `fabriclayout.RepoRecords`, as the `EntryEnded` case does at prepush.go:398, so the side origin could still take is carried to a rescue branch too while `attemptPush` (internal/runpusher/run.go:630-634) skips the pair push. Fix the `movedPastSides` doc and the `stopReason` doc line \"A stopped entry names the side of each of its own branches...\" to say both sides are rescued. Update the `PusherRescuesADivergedOwnBranchAndPausesNothing` row in internal/loomcli/prepush_test.go to want the call `rescue code records`. Update the summary's first bullet in _lym/landing/summary.md to say both tips go to rescue branches."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/rescue.go:102
    summary: PushRescue pushes a pair's tip to origin without the slug's teardown lock, against PATTERN-pair-remote's rule that a pair's remote steps hold it, shared for a push outside a removal
    fix: "Give `PushRescue` the run slug as a parameter, passed from `rescueRunTips` (internal/loomcli/prepush.go:134 and :137) as `seedSlug(location.WorktreeName)`. Before reading the tip, take the slug's teardown lock shared, as `DetachedPush` does at internal/fabricengine/teardownlock.go:106-119: call `ensureTeardownLockDir(l.HubPath, slug)` and then `lock.TryAcquireReadLock(fabriclayout.TeardownLockPath(l.HubPath, slug))`, and release the lock after the push. When the lock is not won, return an error that does not wrap `ErrRescueMoved`, so that `pushPastStop` returns it as an owed rescue. Update `TestPushRescue_KeepsARescueBranchCurrentAndOpensANewOneOverARewrite` to pass the slug."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-owner-machine.md:18
    summary: The owner-machine background still says a hub pause stops a pair's pusher, and that a stopped or origin-ended entry is paused, which the diff no longer does
    fix: "In pattern/PATTERN-owner-machine.md, replace line 18 (\"A hub pause or a Bolt hold of the run stops the pusher's push, and so does a pause of the run once the check stopped it.\") with text saying that only a Bolt hold of the run stops the pusher's push. Replace the bullet's closing line (\"An entry a branch stops, or origin ended while the parent lacks its work, is paused naming what moved.\") with text saying three things: in the pusher's check, a run origin ended and a branch of the run's own that origin moved past, rewound, rewrote or no longer has send their tips to rescue branches and pause nothing; any other stop pauses the run and lets the push go; and the other checks still pause naming what moved."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go:514
    summary: Nothing clears Entry.Rescues once origin takes the branches, so an entry that is kept reuses a stale rescue name on a later divergence, and with opened false that divergence posts no alarm
    fix: "In `recordAttempt` (internal/runpusher/run.go:514), set `entry.Rescues = nil` in the `pushErr == nil` case. In `settleLevelEntry`'s kept path (run.go:544-550), also set `entry.Rescues = nil`. Both edits are in package runpusher, and the field is exported from pushledger. A landed pair push means origin took both branches, so a later divergence opens a new rescue branch and posts its alarm."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go:360
    summary: A divergence whose rescue push fails on every attempt, such as on an auth refusal, posts no orch alarm at all, against the entry's rule that a divergence raises an alarm
    fix: "In `pushPastStop` (internal/loomcli/prepush.go:360-363), when the rescue failed and no rescue branch was opened, post one alarm naming the divergence, `verdict.reason` and the rescue failure. Post it once per divergence, not once per attempt. Deduplicate it with a key recorded the way `announcedBefore` records the parent notice, in a file of its own. Its path is a new function beside `shedrun.ParentNoticeFile`. Unverified: that shedrun is the package that names such a file under PATTERN-lym-files; I did not read shedrun's path functions."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/runpusher/targetreads.go:118
    summary: A beam pair still reads not_fast_forward, rewound and gone refusals, so one push refused between the check and the push ends its pusher and holds every start, and the beam's own commits then reach origin neither on its branch nor on a rescue branch
    fix: "Choose one of two. (a) Accept the beam carve-out, which the change description records as a design decision with no record behind it, and leave the code as it is. (b) Build the rescue for beams: in `TargetRefused`, call `fabricengine.PairRefusalStands` for every pair. Then make `parentPushState` in internal/loomcli/landingdeps.go:1260 read a beam parent's full refusal set through `fabricengine.RefusedPushStands`, so a landing still sees the refusal."
  - id: F7
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/loomcli/prepush.go:294
    summary: Outside the pusher, the pre-push check of the pull request record's push and PR-Review's task push still pauses the run on a diverged or origin-ended branch, while the entry says a divergence never pauses the run
    fix: "Choose one of two. (a) Accept that only the pusher's check rescues and that the other checks still pause, as the change description's design decisions chose. (b) Make the non-pusher check stop its push without pausing when the verdict names sides to rescue: in `guard` (internal/loomcli/prepush.go:297-306), skip `c.pause()` when `len(verdict.rescue) > 0` and post the stop as stopped, not paused."
  - id: F8
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/loomcli/pusher.go:110
    summary: Every pusher but the board's now passes a hub pause at the network gate, so a hibernate's hub pause no longer holds pushers, and a push can start after hibernate confirmed that no network operation is in flight
    fix: "Choose one of two. (a) Accept that a push may be cut by a suspend and is retried after wake. (b) Keep the hibernate's hub entry holding the pushers: exempt them only from the hub entries that are not the hibernate's, through a per-entry exemption like `pauserecord.SetGateExempt`, in place of `SetGateExemptAll`. Unverified for (b): how hibernate's hub entry is told apart from an operator's; I read internal/hibernateengine/watch.go:569-606 but not the writer of its entry."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/runpusher/seams_test.go:130
    summary: No test pins that a not_fast_forward, rewound or gone refusal no longer holds a non-beam pair's pusher while a beam pair's still does, and a break here brings back the halt of sync this task removes
    fix: "In the test that already drives `TargetRefused` in internal/runpusher/seams_test.go, add rows that write a failed-push record of class `not_fast_forward` for a pair's code branch. Assert that `TargetRefused` reads false for a pair that carries no beam, true for a beam pair, and true for a record of class `auth`. Unverified: whether that test's fixture can write a failed-push record and a beam task on the board; I read only the line the code-tests lens cites."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/prepush.go:117
    summary: rescueRunTips, which keeps one rescue branch per side across attempts and reopens one on ErrRescueMoved, has no test; the guard test stubs it and the fabricengine test drives PushRescue alone
    fix: "Extend `TestPushRescue_KeepsARescueBranchCurrentAndOpensANewOneOverARewrite`, or add one broad loomcli tier-1 test over a real pair, that calls the seam `rescueRunTips(location)` three times: first with no ledger entry, then after a commit, then after an amend. Assert the `opened` flags true, false and true. Assert that the ledger entry's `Rescues` names the second rescue branch after the amend. Unverified: that internal/loomcli has a tier-1 pair fixture like fabricengine's `newSyncPair`."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/pusher.go:110
    summary: No test pins that the records and landing pushers pass a hub pause at the gate while the board's pusher still yields
    fix: "Move the exemption into a small function in internal/loomcli/pusher.go that takes the target kind and installs `pauserecord.SetGateExemptAll` for every kind but `runpusher.KindBoard`. Add rows to an existing loomcli test that install a gate and assert `pauserecord.GateExemptsAll()` after the call: true for the records and landing kinds, false for the board kind."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go:147
    summary: When the ledger write fails after a successful rescue push, the next attempt finds no name, opens another rescue branch and alarms again, and the error misreports the failure as a failed rescue push
    fix: "In `pushPastStop` (internal/loomcli/prepush.go:362), word the error so that it names a failed write of the rescue record apart from a failed push. In `rescueRunTips` (prepush.go:146-157), return the ledger error tagged as such: wrap it with `fmt.Errorf(\"record the rescue branches: %w\", err)`."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go:356
    summary: On a single-repository hub's records side, the alarm names rescue/<branch>/<stamp> as a branch, but origin holds it under the records namespace and not under refs/heads
    fix: "Have `PushRescue` (internal/fabricengine/rescue.go:117-124) return the ref origin holds, mapped through the namespace `ns`. Add it to `fabriclayout.Rescue` as a field the alarm at internal/loomcli/prepush.go:356 names, so that on a single-repository hub the alarm gives the namespaced ref."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go:405
    summary: The rescue alarm takes the entry's way forward, which is that of the first stopping own branch, so when a dirty branch stops beside the diverged one the alarm can name the dirty branch's fix in place of how to settle the divergence
    fix: "In `stopReason`'s `EntryStopped` case, build the rescue verdict's way forward from the `WayForward` of the own branches `movedPastSides` names, read from `report.Branches`, and use `entry.WayForward` only when none carries one."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/pusher.go:112
    summary: SetGateExemptAll lets a pair pusher's git calls pass a Bolt hold too, so a hold placed during an attempt no longer holds that attempt's reconcile or push
    fix: "For a pair target, keep the Bolt hold of the run holding the gate: exempt only the hub-scoped entries, through a per-entry exemption, not `SetGateExemptAll`. Or, before the push in `attemptPush` (internal/runpusher/run.go:642), re-read `deps.PauseHolds` once the guard has run and return `errPauseHolds` when a hold has appeared."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenderengine/doc.go:43
    summary: The doc still names a hub pause among what may have held a pair's pusher back
    fix: "In internal/tenderengine/doc.go:43, change \"A hub pause, a Bolt hold or a stop of its pre-push check may have held that pusher back.\" to \"A Bolt hold or a stop of its pre-push check may have held that pusher back.\""
---

### [BLOCKING] A diverged side's rescue leaves the other side's commits off origin

**Location:** internal/loomcli/prepush.go:405, with internal/runpusher/run.go:630-634
**Issue:** `movedPastSides` names only the diverged repository side.
On a rescue verdict, `attemptPush` returns `ErrRescueOwed` before `deps.Push`, so the side that did not diverge is neither pushed nor rescued.
An amend on the code branch, the incident's own shape, therefore keeps every records commit of the run off origin.
That defeats the entry's rule that nothing stops a run's commits from reaching origin.
The scope lens reported the same gap.

### [BLOCKING] The rescue push runs outside the slug's teardown lock

**Location:** internal/fabricengine/rescue.go:102
**Issue:** The `PATTERN-pair-remote` entry says remote steps hold the slug's teardown lock, and its background's slug-remote-order rule says the lock is shared for a pair push outside a removal.
`PushRescue` runs in the guard, before `pairteardown.PushRun` takes that lock, so a teardown can archive and remove the pair while a rescue push of its tip is in flight.
The violation of a listed constraint is blocking.

### [MEDIUM] PATTERN-owner-machine background contradicts the new pusher behaviour

**Location:** pattern/PATTERN-owner-machine.md:18
**Issue:** It still states that a hub pause stops the pusher's push, and that a stopped or origin-ended entry is paused.
The diff's pusher passes a hub pause and rescues without pausing.
The lens raised this as blocking. It is kept at medium because the stale text breaks no listed constraint and no code, but it misleads every reader of the rule document.

### [MEDIUM] Entry.Rescues is never cleared

**Location:** internal/runpusher/run.go:514
**Issue:** An entry kept for landings, held records, dropped landings or hand-overs, or one that stays ahead, carries an old rescue name into a later divergence.
A tip that descends from the old rescue tip fast-forwards it with `opened` false, so no alarm is posted.
The change description's claim that the ledger forgets the rescue once the pair is level holds only when the whole entry is removed.

### [MEDIUM] A rescue that keeps failing alarms no one

**Location:** internal/loomcli/prepush.go:360
**Issue:** The divergence goes to the log alone when every rescue push fails.
The old path's pause notice reached the orch, and the entry says a divergence raises an alarm.
The scope lens reported the same gap at low.

### [MEDIUM] Beam pairs keep the halt

**Location:** internal/runpusher/targetreads.go:118
**Issue:** The carve-out is the writer's own design decision, and the board entry does not grant it.
With it, a beam's own commits stop reaching origin after one refused push between check and push.
The fix also touches the landing step's read of a beam parent's refusal, so the parent decides.
The scope lens reported the same gap.

### [MEDIUM] Non-pusher checks still pause on a divergence

**Location:** internal/loomcli/prepush.go:294
**Issue:** The pull request record's push and PR-Review's task push pause the run on a diverged or origin-ended branch, while the entry says a divergence never pauses the run.
The change description chose this, and no record entry backs it.

### [MEDIUM] Hub-pause exemption reaches hibernate's pause

**Location:** internal/loomcli/pusher.go:110
**Issue:** Hibernate confirms a pause by reading no network operation in flight under a live hub entry (internal/hibernateengine/watch.go:576-606).
Before the diff, the gate held a pusher's later git calls while that entry stood.
Now every pusher but the board's passes the gate, so a push can start between confirmation and suspend, and pushers in a rescue loop keep making network calls under the pause.

### [MEDIUM] TargetRefused's new filter is untested

**Location:** internal/runpusher/seams_test.go:130
**Issue:** The filter is what lets a pair's pusher start again after a refusal origin moved past.
No test writes such a record and reads `TargetRefused` for a beam pair and for a pair that carries no beam.

### [MEDIUM] rescueRunTips is untested

**Location:** internal/loomcli/prepush.go:117
**Issue:** The name kept in the ledger, the reopen on `ErrRescueMoved` and the `opened` flags that drive the alarm run only under a stub in the guard test.

### [MEDIUM] The pushers' hub-pause exemption is untested

**Location:** internal/loomcli/pusher.go:110
**Issue:** A dropped or misplaced `SetGateExemptAll` would hold the prime's records and the landing target under a hub pause again, and no test catches it.

### [LOW] A failed ledger write repeats the alarm and misreports itself

**Location:** internal/loomcli/prepush.go:147
**Issue:** The pushed rescue is not recorded, so each later attempt opens a new branch and alarms again, and the error says the rescue push failed.

### [LOW] Single-repository hub alarm names a ref origin holds elsewhere

**Location:** internal/loomcli/prepush.go:356
**Issue:** The records side's rescue branch is pushed under the records namespace, but the alarm names it as a plain branch.

### [LOW] Rescue alarm can carry another branch's way forward

**Location:** internal/loomcli/prepush.go:405
**Issue:** `ClassifyEntries` takes the first stopping own branch's way forward, which need not be the diverged branch's.

### [LOW] The exemption also passes a Bolt hold mid-attempt

**Location:** internal/loomcli/pusher.go:112
**Issue:** `ExemptAll` exempts every live entry, so only the next attempt's `PauseHolds` read sees a hold placed during an attempt.

### [LOW] tenderengine doc still names a hub pause

**Location:** internal/tenderengine/doc.go:43
**Issue:** A hub pause no longer holds a pair's pusher.

## Rejected

- Affected-set lens F1 at BLOCKING: kept as F3 at MEDIUM, since a stale background sentence is a consistency gap, not a breach of a listed constraint.
- Scope lens finding 2: duplicate of F1.
- Scope lens finding 3: duplicate of F6.
- Scope lens finding 4: duplicate of F5.
