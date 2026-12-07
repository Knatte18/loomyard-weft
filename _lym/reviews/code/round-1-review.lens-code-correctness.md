```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the nudge diff. I traced each new or changed function and branch.

## Per function and branch: the case I ran, and whether it is correct

- **`knockOffRun` → `carryNudge` call site, run not paused, `readKnockOffStop` or `Pause` read fails.** It returns `recorded`, so the nudge is kept. Correct.
- **`carryNudge`, `nudge.ID == 0`.** Returns zero. Correct.
- **`carryNudge`, idle stall nudged, then the agent reads or answers the nudge.** The fresh activity removes the run from `quietRuns`, or changes `idleSince` and with it the idle key `idle-&lt;row&gt;-&lt;idleSince&gt;` (`runstall.go` `readRunningStalls`). The result is `!stands`, so `EndedAt` is set and a lym-settle is recorded. **Incorrect**, see F1.
- **`carryNudge`, overrun stall nudged, then the agent takes a turn to answer.** `RunningTurn` sets `atWork`. The `atWorkRuns` branch keeps only a *chased* overrun stall, and a nudged stall has `ChasedAt == 0`, so the stall is dropped and a lym-settle is recorded. **Incorrect**, see F1.
- **`carryNudge`, a declared wait goes up during the nudge wait.** In `declaredWait`, `waiting == true` adds no idle or overrun stall, so the stall reads gone and a settle is recorded. This is arguably a real change of state. Included in F1 as a related path.
- **`carryNudge`, `runNotices` fails its state read.** The maps are already reset to empty before the early return, so `quietRuns` and `unreadQuiet` are both empty and the idle stall reads gone. `knockOffs` reads the same file right after; if that read succeeds, a false settle follows. **Incorrect**, see F3 (LOW).
- **`carryNudge`, idle and overrun stalls at one place, idle nudged first.** Idle ends on the agent's reply while overrun stands. `nudge.Stall` is the idle key, so a settle is recorded although the overrun stall still stands. On the same tick, the overrun stall's `nudgeFirst` sees `EndedAt` set and hands on at once with the line "the run moved after the nudge and stalled again at the same row". That claim is false. **Incorrect**, see F2.
- **`carryNudge`, child halts (`left`) before hand-on.** A lym-settle is recorded, worded "the stall ended after the dobby's nudge". The run did not settle; it reached a halt, which takes its own path. **Questionable**, see F4 (LOW).
- **`carryNudge`, `left` after hand-on.** Returns zero, so the next visit can be nudged again. Correct.
- **`holdKnockOffs`, pause during the wait.** Keeps `Nudge`. Correct.
- **On lift, `nudgeFirst`'s wait clock.** `AwakeSince(nudge.At, now, sleeps)` leaves only machine sleeps out, not pause intervals. A pause longer than ten minutes therefore uses up the wait. After the lift, the next chase (re-counted from `LiftedAt`) hands on at once with "gave no reply within 10 minutes", though the agent was paused for that time. The stall clocks (`stallElapsed`, the row clock) do pass `paused`. **Incorrect**, see F5 (LOW).
- **`nudgeFirst`, nil seams, wrong kind or level below full.** Returns `false, ""`. Correct.
- **`nudgeFirst`, `rowAgents[slug]` empty** (no agent run read, or `judgeAgents` given `len(runs)==0`). Goes on without a nudge. Correct as documented.
- **`nudgeFirst`, `Nudge` errors.** Logged once per episode; the stall goes to the piecer on the same tick. Correct as documented.
- **`nudgeFirst`, nudge sent.** Returns `waiting`, and `ChasedAt` stays zero. On later ticks, the stall stays due and re-enters `nudgeFirst`. Correct.
- **`nudgeFirst`, `NudgeReply` errors on every tick** (stale id: `WaitReply` answers "not one you posted"). Failure logged; the wait ends at ten minutes and hands on with "no reply within 10 minutes". This is bounded. Correct.
- **`nudgeFirst`, reply read.** `Replied` and `Reply` are set and the wait goes on until ten minutes are up. Correct as designed.
- **`nudgeFirst`, unanswered.** Hands on at once. Correct.
- **`nudgeFirst`, piecer and orch send both fail after `HandedAt` is set.** `ChasedAt` stays zero. The next tick returns the same outcome and retries. Correct.
- **`nudgeFirst`, level drops from full to halts while a nudge is pending.** The level gate returns `false, ""` first, so the stall goes to the orch without the outcome of the nudge that was sent. The halts row gives no piecer, so the orch gets a bare chase and is not told the agent was asked. **Minor**, see F6 (LOW).
- **`nudgeFirst`, second slow stall at the same place on the hand-on tick.** The first stall gets `ChasedAt=now`, and `coverStall` covers the second (slow by slow). Correct only because `coverStall` runs before `chaseStall` for each index. Not a finding.
- **`nudgeOutcome`, each case.** The texts are right, apart from the "run moved" tail, which F2 makes false.
- **`recordNudgeSettle`, batched append succeeds.** Returns. Correct.
- **`recordNudgeSettle`, `deliversBatched` false and `sendOrch` fails.** The event is recorded as batched and the line is not retried. This matches the stated contract. Correct.
- **`sameNudge`.** Every field is compared, times by instant. Correct.
- **`judgeAgents` agent pick.** First run on equal `LastActivity`, else the newest. Correct.
- **`runNotice`, child unreadable.** `rowAgents` is not set and `unreadQuiet` is set, so the idle stall is kept and no nudge goes. Correct.
- **`GoClient.ReplyOutcome`, no outcome.** The client gets `Pending`, the 2s timer fires and `ErrWaitTimeout` maps to `""`. The server's `watchClose` sees the close and cancels the waiter. Correct, but the probe tick blocks 2s per run on each read. Two slow stalls on one tick read twice only while neither read gets an outcome. Not a finding.
- **`ReplyOutcome`, reply present.** `settledOutcomeLocked`: the program `From` is not external, so the oldest reply comes back with its message. Correct.
- **`ReplyOutcome`, unanswered or undelivered.** Mapped to Unanswered or Returned. Correct.
- **`ReplyOutcome`, daemon down.** `connect` starts it. Correct.
- **`dobbyNudgeReply`, empty or unknown outcome kind.** Zero reading. Correct.
- **`dobbyNudge`.** Same scoped program name as `ReplyOutcome`, so the `WaitReply` sender check passes. Correct.

## Findings

**F1 — BLOCKING — design**
- Location: `internal/dobbyengine/nudge.go`, `carryNudge`, and its call in `internal/dobbyengine/knockoff.go` `knockOffRun`.
- Summary: the agent answering the nudge ends the nudged stall, so a lym-settle is recorded although the run did not move.
- Detail: an idle stall ends when the quiet finding clears or its `idleSince` key changes on any agent activity (`runstall.go` `readRunningStalls`, `add(... Key: idle-&lt;row&gt;-&lt;idleSince&gt;)`). An unchased overrun stall is dropped while `atWorkRuns` holds, and an agent mid-turn sets it (`runnotice.go` `judgeAgents`: `stamp.atWork = ... session.RunningTurn()`; `runstall.go`: `case d.atWorkRuns[slug]` keeps only a chased stall). A nudged stall is never chased during the wait (`knockoff.go` `chaseStall` returns before `ChasedAt` is set).
- Consequence: the nudge's own delivery and reply produce `!stands` → `EndedAt=now` → `recordNudgeSettle`. The change description says "A reply alone does not end it, since the run has to move". The new test's settle case asserts this very path (`piecer_test.go`, the `moves: true` case).
- What follows: once the agent goes idle again at the same row, the next stall at that visit hands on at its chase with "the run moved after the nudge".
- Evidence: `internal/dobbyengine/runstall.go` in `readRunningStalls` (idle `add`, and the `atWorkRuns` case); `internal/dobbyengine/nudge.go` lines 491-505.

**F2 — MEDIUM — design**
- Location: `internal/dobbyengine/nudge.go`, `carryNudge` and `nudgeOutcome`.
- Summary: with an idle and an overrun stall at one row visit, the nudge is tied to whichever went first. If that one ends while the other stands, a false settle is recorded and the other is handed on at once with "the run moved after the nudge and stalled again at the same row".
- Detail: `stands` checks only `nudge.Stall`. `nudgeOutcome` appends the "moved" tail whenever `EndedAt` is set.
- Evidence: `nudge.go` lines 475-477 and 496-499; `knockoff.go` `coverStall`, which does not cover an unchased stall.

**F3 — LOW — design**
- Location: `internal/dobbyengine/runnotice.go`, `runNotices`.
- Summary: a failed state read returns after `quietRuns` and `unreadQuiet` were reset to empty, so on that tick the idle stall reads gone and `carryNudge` records a false settle.
- Detail: this path predates the diff, which only adds `rowAgents` to the same reset. The diff makes it record an event.
- Evidence: `runnotice.go` lines 199-207.

**F4 — LOW — design**
- Location: `internal/dobbyengine/nudge.go`, `carryNudge`.
- Summary: a child that leaves the running state (halts) during the nudge wait records a lym-settle "the stall ended after the dobby's nudge", though the run stopped rather than settled.
- Evidence: `nudge.go` lines 495-499 (`left := child.State != childStateRunning || ...`).

**F5 — LOW — design**
- Location: `internal/dobbyengine/nudge.go`, `nudgeFirst`.
- Summary: the ten-minute wait counts paused intervals as awake time. A pause during the wait spends it, and after the lift the stall hands on reporting "no reply within 10 minutes".
- Detail: the stall clocks leave pauses out (the row clock passes `paused`).
- Evidence: `nudge.go` line 447 `pauserecord.AwakeSince(nudge.At, now, sleeps)`; compare `runstall.go` `pauserecord.AwakeSince(sight.Since, now, tick.sleeps, paused)`.

**F6 — LOW — design**
- Location: `internal/dobbyengine/nudge.go`, `nudgeFirst`.
- Summary: when the level drops from full while a nudge stands, the level gate returns before the recorded nudge is read, so the orch's chase line leaves out that the agent was already nudged.
- Evidence: `nudge.go` line 419.

Tool calls:
1. Read `internal/creelengine/sweep.go` `sweepOnce`, to see whether replies to the dobby's program name move on to another strand. The manifest held only the comment lines.
2. Read `internal/creelengine/fallback.go` `fallBack`, for the same reason. It moves only mail with a fallback tag, so it gave no finding.

No throwaway repositories created.
