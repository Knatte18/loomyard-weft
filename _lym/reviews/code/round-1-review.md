---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go#awaitInterval
    summary: After every wait awaitInterval recomputes due from deps.Now(), which a real timer leaves just past the round, so roundAt moves to the next round each pass and a pusher never makes a timed attempt; only a push-now mark gets one through.
    fix: "In awaitInterval, compute the target round once from the entry read before the first wait (roundAt(due, baseInterval(deps)), with due as now for a first attempt and later(now, LastAttempt+interval) otherwise), then loop: return once !deps.Now().Before(target), else deps.Wait(ctx, target.Sub(deps.Now()), nil), re-read the entry, honour PushNow as today, and recompute target only when the entry's LastAttempt or IntervalS changed. In run_test.go add a runFake field (for example waitOvershoot time.Duration) that the fake Wait adds to f.now after d, and a TestRun row that sets it to time.Millisecond with f.now = f.now.Add(13 * time.Second) and f.ahead = aheadTimes(1), wanting wantPushes 1, wantLocks 1, wantWaits seconds(47). Unverified: the exact name of the fake's fields beyond f.now, f.ahead and f.waits read at run_test.go:130-150."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gitrepo/pushround.go:24
    summary: The round's queue, outcome and temp files (lym-push-round/*.push, *.outcome, *.tmp) are never-tracked lym state placed in the git common dir, which PATTERN-lym-files forbids; its one git-dir exception, a push lock, covers only lym-push-round.lock.
    fix: "In pattern/PATTERN-lym-files.md, Tracked-file locks section, replace the bullet `A push lock lives in the git dir.` with `A push lock lives in the git dir, and a push round's queued pushes and their outcomes live beside it in the repository's common git dir, since every worktree and process of that repository shares the round.` The files cannot move under .lym: the round is keyed by the common git dir, which every worktree of the repository shares, and gitrepo names no lymdirs path."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gitrepo/pushround.go#pushInRound
    summary: pushInRound writes its request file before pauserecord.Admit, so a process the pause gate holds has its push sent by another process's round during the pause.
    fix: "In pushInRound, call leaveGate := pauserecord.Admit(pushRoundGateOp) and defer leaveGate() before os.MkdirAll and writeRoundFile, so the request is queued only once the process has passed the gate; keep the lock acquire, its error path removing requestPath, and the deferred removal as they are. Update the doc comment's second sentence to `It passes the pause gate, queues the push and takes the round lock, waiting while another process holds it.`"
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go#recordAttempt
    summary: LastAttempt is stamped with deps.Now() after the pre-push check, the round window and the push, so LastAttempt+interval falls past the next round and a target that stays owed pushes every second round, 2 minutes at the 60 s default, against the template's `seconds between two pushes of one branch`.
    fix: "Have awaitInterval return the round it waited for (the zero time when a push-now mark ended the wait), pass it from pushUntilLevel to recordAttempt, and stamp entry.LastAttempt with that round when it is non-zero, else with deps.Now() as today; the next due time then falls on the next round. Add a TestRun row with f.ahead = aheadTimes(2) whose fake push advances f.now by a few seconds, wanting the second attempt's wait to be seconds(60) minus that advance. Unverified: whether runFake has a hook on the push to advance f.now; add one if not."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/pushround.go#runPushRound
    summary: A refspec whose source no longer resolves (a branch deleted between queueing and the round) makes git abort the whole push with no per-ref line, so pushBatch fails every other ref of the round, against the goal's `without holding back the other refs`.
    fix: "In runPushRound, after reading each request and before adding it to a batch, resolve its source (the refspec before the colon) with r.ResolveSHA; when that fails, write the request's outcome with roundOutcomeOf of that error, remove the request file, and leave it out of the batch. pushBatch keeps failing every ref on a no-line failure, which then covers only failures of the push as a whole, such as an unreachable origin."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gitrepo/push.go#PushTag
    summary: The goal asks that an immediate push a teardown needs joins or starts the round, but PushTag, DeleteRemoteBranch, DeleteRemoteBranchLeased and UpdateRemoteBranchLeased, which the teardown's archive and destroy paths call (fabricengine archive.go:85, destroy.go), still each open their own connection; no ruling or added entry narrows the goal to plain pushes.
    fix: "Send PushTag's refspec (refs/tags/<tag>:ns.Tag(tag)) and DeleteRemoteBranch's delete refspec (:<origin ref>) through r.pushInRound, keeping their error wrapping. For the leased update and delete, add a lease field (the expected SHA) to roundRequest, have pushRefspecs pass --force-with-lease=<destination>:<sha> for each leased request of the batch, and map a ref whose own line holds `stale info` to ErrLeaseRejected as today. Unverified: the per-ref line git prints for a delete of an absent remote ref in a push of several, which pushBatch must not read as landed."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gitrepo/pushround_integration_test.go:596
    summary: No row pins a client-side rejection or a no-line failure inside a push of several; a break there would make recordLandedPush write tracking refs for refs origin never took.
    fix: "Add rows to TestPushRound_SendsTheQueuedBranchesOfARepositoryInOnePush, with a table field for a step run while the round lock is held: (a) one branch made non-fast-forward against origin, wanting ErrPushRejected for it, nil for the others and their tips on origin; (b) one branch deleted locally after awaitQueuedPushes (with F5's fix), wanting an error for it and the others landed; (c) the origin URL pointed at a missing path, wanting every PushBranch to fail and no refs/remotes/origin ref moved."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/pushround.go#pushInRound
    summary: When runPushRound drops the holder's own request as unreadable, no outcome is ever written and pushInRound runs rounds, each a git push under the lock, forever.
    fix: "In pushInRound's loop, after runPushRound returns and takeRoundOutcome again reports no answer, stat requestPath; when it is gone, return an error naming it (`gitrepo: the queued push %s was dropped unanswered`)."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md:66
    summary: The teardown rule says the weft branch push `goes alone`, while the added bullet says a teardown's push joins its repository's round and may share a git push with other queued refs.
    fix: "In pattern/PATTERN-pair-remote.md, change the rule line `A teardown's push of a weft branch it archives and deletes goes alone` to `... goes with no code branch` and the bullet at line 66 `pushes the weft branch alone, with no code branch,` to `pushes the weft branch with no code branch, in its repository's push round,`."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md
    summary: The declared list's entry for the pusher's interval wait in internal/runpusher/run.go still says only that it waits from fabric.push_interval_s doubling to the ceiling, without the round alignment the diff adds.
    fix: "Extend that entry to say that each wait ends on the next push round, a multiple of fabric.push_interval_s on the wall clock, a first attempt's wait included."
---

### [BLOCKING] The pusher's interval wait never ends on a real clock

**Location:** `internal/runpusher/run.go#awaitInterval`

**Issue:** The loop sets `due := deps.Now()` on every pass and rounds it up with `roundAt`.
The production wait (`waitForPushNow`) returns when `timer.C` fires, always at or after the deadline, so on the next pass `Now()` lies nanoseconds past the round and `roundAt` returns the following one.
For a first attempt and for any attempt whose `LastAttempt+interval` has passed, `remaining` is therefore never `<= 0`; the pusher waits forever unless a push-now mark arrives.
`TestRun` misses it because its fake `Wait` sets `f.now = f.now.Add(d)` exactly (`run_test.go:142`).

### [BLOCKING] Round queue files sit outside `.lym`

**Location:** `internal/gitrepo/pushround.go:24`

**Issue:** `PATTERN-lym-files` places every never-tracked file under `.lym` and allows the git dir only for a push lock.
`lym-push-round/` holds request, outcome and temp files, not a lock, and the diff neither moves them nor amends the rule.

### [MEDIUM] A paused process's push leaves through another process's round

**Location:** `internal/gitrepo/pushround.go#pushInRound`

**Issue:** The request is written before `pauserecord.Admit`, which waits while a pause covers the process (`pauserecord.Network`).
A round held by an uncovered or exempt process, such as a pair's pusher, reads every queued request and pushes it, so the covered process's ref reaches origin during the pause.

### [MEDIUM] Attempts land every second round

**Location:** `internal/runpusher/run.go#recordAttempt`

**Issue:** `recordAttempt` runs after `attemptPush`, which includes the pre-push check, the 5 s round window and the push, so `LastAttempt` lies seconds past the round.
`awaitInterval` then targets the first round at or after `LastAttempt+interval`, which is the round after next.
A steadily owed target pushes every 120 s at the 60 s default, and a doubled interval stretches the same way.

### [MEDIUM] One unresolvable source fails the whole round

**Location:** `internal/gitrepo/pushround.go#runPushRound`

**Issue:** `pushBatch` fails every refspec when git's stderr shows no per-ref line.
Git aborts a push of several with no such line when one source does not resolve (`error: src refspec ... does not match any`, checked by the correctness lens in a scratch repository).
The innocent pushes get a non-owed git error, so their pushers stop or back off.

### [MEDIUM] Teardown tag pushes and remote deletes stay outside the round

**Location:** `internal/gitrepo/push.go#PushTag`

**Issue:** The goal's idea says an immediate push a landing or teardown needs joins or starts the round.
The diff routes only plain pushes; the teardown's archive tag push and its remote-branch deletes and leased updates still run `git push` alone.
The change description's design decision to leave them alone is the writer's own call; the record carries no added entry or ruling for it.

### [MEDIUM] Multi-ref failure branches have no test

**Location:** `internal/gitrepo/pushround_integration_test.go:596`

**Issue:** The existing rejection tests push one refspec per round and reach only `pushBatch`'s single-refspec branch.
The client-side rejection branch and the no-line failure branch decide whether a ref is recorded as landed, and a break there writes tracking refs origin does not hold.

### [LOW] A dropped own request loops the holder

**Location:** `internal/gitrepo/pushround.go#pushInRound`

**Issue:** `runPushRound` removes a request it cannot decode without answering it; when it is the holder's own, `pushInRound` never sees an outcome and keeps running rounds under the lock.

### [LOW] PATTERN-pair-remote says a teardown's weft push goes alone

**Location:** `pattern/PATTERN-pair-remote.md:66`

**Issue:** "Alone" meant with no code branch; with rounds, the push can share a git push with other refs of the repository, which the new bullet states and the old wording contradicts.

### [LOW] PATTERN-daemon-wakeups describes the old pusher wait

**Location:** `pattern/PATTERN-daemon-wakeups.md`

**Issue:** The entry for the pusher's interval wait does not mention that waits now end on wall-clock rounds.

## Rejected

- `absoluteLocalURL` rewriting an unconfigured remote name that matches a file in the worktree (code-correctness F4): git itself reads an unconfigured remote name as a path relative to the working directory, so making it absolute keeps the meaning git gives it when the holder pushes from another checkout.
- Partial, schedule-dependent coverage of the outcome round trip (code-tests item 5): the lens raised no finding, and the declined row's error reaches `ErrPushRejected` whichever goroutine holds the round.
