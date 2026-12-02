---
verdict: APPROVED
prior:
  - id: F17
    status: resolved
    answer: "D5 now writes a strand's verdicts into the intake record before it prints issue text or writes the board, and fails closed naming the strand's end or a retry. I walked every verb of the group in internal/boardcli/intake.go: list and import are the only ones that print text the strand has not seen, and close reads the issue but prints only its number and completed flag. The acceptance row sits in a boardcli test, where list --full lives."
  - id: F18
    status: open
    answer: "The prime-level tracking, the full-since and full-left times and the gap rule close the cases F18 named when the dobby runs at full, but three holes stay: the full-left time is the tick that notices the dip, the gap rule runs on a triage tick only, and 'two tick intervals' names no fixed quantity."
  - id: F19
    status: open
    answer: "D9 now names appenders for syncBoard, pushOwnerCommit and pullBolt, and fabric is to return the push replay's losses, but a push that fails after a replay applied loses them, and the dobby's catch-up pull replays with no named appender."
  - id: F20
    status: resolved
    answer: "D8 now commits every append's own line in the lock hold that wrote it, through a new fabricengine verb that takes no lock, and Scope lists that verb. The pull's dirty verdict is raised only for a path the replay or fast-forward touches (internal/fabriccore/boltpull.go:153,160), so a committed event file never blocks a pulled write. The one stated exception, a failed commit, logs and starts the pusher."
findings:
  - id: F21
    carries: F18
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:160
    summary: "D6 still lets a bug note filed while the prime sat below full, or while no dobby ran, come due when the prime returns to full: the full-left time is the time of the tick that first reads the prime below full, so a note filed after the last full tick and before that tick is created before it and is not held, and so is a note filed during an outage that began at full and ended with the dobby restarting below full, since the gap rule runs only on a triage tick and the restart tick, which is no triage tick, records itself as the last tick; and the gap bound 'two tick intervals' names no quantity, since the dobby's wait between ticks is the probe interval while a run is in flight and doubles to dobbyengine's idleCeiling of one minute while idle."
    fix: "In D6, (1) store as the full-left time the time of the last recorded tick that read the prime at `full`, set on the first tick that reads it below `full`, so a note created at or after that last full tick and before the full-since time is held, and say the notes filed between the last full tick and the dip's notice are held on purpose; (2) run the gap rule on every tick that records, whatever the prime's level, putting every unseen bug note created since the last recorded tick in the held set when a tick comes more than the gap bound after it, so a dobby restarted below full holds what was filed while it was down; (3) name the gap bound as one constant, such as twice `idleCeiling` (unexported in internal/dobbyengine/loop.go:29, which the dobby's state code in the same package reads), in place of 'two tick intervals'. Add to the D1-D6 acceptance bullet one row: a bug note under a beam at `full`, created while the dobby was down with the prime lowered to `true`, is held when the dobby restarts below `full` and the prime then returns to `full`. Unverified: the default of `notice_probe_s`, which sets the shortest wait, since only loop.go's use of the probe interval was read."
  - id: F22
    carries: F19
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:262
    summary: "D9's replay-loss bullet has no appender for two replays of a local board write: a push whose replay applied and whose push then failed, and the dobby's catch-up pull. retryBoltPush replays once per rejection and then pushes (internal/fabricengine/pushclassified.go:1144-1153), and replayBoltOntoUpstream hands its ReplayOutcome only to logReplay (pushclassified.go:1185) and returns (deferred, err), so a second rejection or a transport failure after an applied replay returns an error with the losses unreported, and a later pass finds the local commits already on origin's and reports nothing; the bullet's 'once the pull or push has returned' also reads as a clean return. The dobby's catch-up pull, pullBoltForCatchUp in internal/battencli/catchup.go:168 (the PullBolt dependency of internal/dobbyengine/catchup.go, run after the dobby sleeps), calls Bolt.Pull and drops the outcome, and it is neither in boardengine nor in beamcli, so the sentence leaves it log-only."
    fix: "In D9's replay-loss bullet, (1) say fabric returns the replay's lost and refused changes from `Bolt.Push` and `Bolt.PushRecorded` together with the push's error, accumulated over every replay the push's retries ran, and that `syncBoard` and `pushOwnerCommit` append their events before they return a failed push's error as well as after a clean push; (2) name `pullBoltForCatchUp` in internal/battencli/catchup.go as a fourth appender beside `pullBolt`, appending under a fresh board lock with D8's bounded wait after its pull returns, and keep the sentence that the pulls and pushes outside these four only log. Unverified: whether fabric is better to carry the outcome in the `Mutations` record the callers already pass than in the return types of `Bolt.Push` and `Bolt.PushRecorded`, since only retryBoltPush, replayBoltOntoUpstream and pushClassified's run loop were read; the plan writer picks the carrier."
---

### [MEDIUM] D6 leaves two ways for a note filed below full to come due, and its gap bound names no quantity

**Location:** `_lym/discussion/decision-record.md:160`
**Issue:** Carried from F18.
The held-set rules are right for a dobby that runs at `full` through the outage and for a note filed well inside a dip, which is what the first fix covered.
Two paths still escape.
The full-left time is the tick that first reads the prime below `full`, so a note created between the last full tick and that tick is created before it, is no bug note that was missing on the last tick, and is listed when the prime returns.
A dobby that was down while the prime was lowered and restarts below `full` records its first tick as the last recorded tick; the gap rule runs only on a triage tick, so the outage's notes, already in the recorded set, are neither held by the full-left rule nor by the gap rule.
`dobbyengine`'s wait between ticks is not a fixed interval (`nextWait` returns zero, the probe interval, while a run is in flight and doubles to `idleCeiling` while idle), so 'two tick intervals' leaves the plan writer a choice between holding every fresh note after an idle tick and holding none after an outage.
One change settles the first two: store the last full tick's time as the full-left time, and run the gap rule on every recording tick.

### [MEDIUM] D9 has no appender for a push that fails after its replay applied, nor for the dobby's catch-up pull

**Location:** `_lym/discussion/decision-record.md:262`
**Issue:** Carried from F19.
The fix names `syncBoard`, `pushOwnerCommit` and `pullBolt`, and `retryBoltPush`'s replay fills the same `ReplayOutcome` the pull's does, so the design is buildable.
The push path loses the losses when the push fails after the replay: the replay rewrote the local branch, and the next pass finds nothing to replay.
The dobby's catch-up pull replays local commits after a sleep and is named nowhere.

## Rejected

- D5 fails open through a failed verdict write: not a defect.
  `list` and `import` write the verdicts before printing or writing the board, a trust read that fails refuses the write, and `close` prints no issue text, so any text in the strand's context was preceded by a successful verdict write; the refusal names a retry, or the strand's end once the record is cleared.
- D8 leaves an event line uncommitted past the hold that wrote it: not a defect beyond the stated failed-commit exception.
  The dirty verdict reads only the paths a replay or fast-forward touches, a failed append writes no line, and the new Bolt verb is named as new and listed in Scope, so no existing seam is claimed.
- D6's hold rule for a note filed under a beam at `full` while the prime sat below `full`, with the dobby running: held by the full-left and full-since times as written; the carried finding covers only the first-tick window.
