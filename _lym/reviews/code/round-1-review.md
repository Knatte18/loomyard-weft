---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/dobbyengine/pushsummary.go:154
    summary: "The restart at a wake also holds back a refused push, which the Goal says still reaches the orch at once; before the diff a refusal that had stood past the threshold was reported at the first tick after the wake, now it waits a whole further threshold."
    fix: "In internal/dobbyengine/pushsummary.go, give `owedLine` a further bool result that is true only on its `refused` branch, and in `summarisePushes` (its only caller) collect it into a `refusedStands` bool over the owed entries. Apply the wake condition only while no refused push stands: `if now.Sub(period.Since) < threshold || (!refusedStands && pauserecord.WokeWithin(threshold, now, record.Sleeps)) { return nil }`. Say in the comments of `pushSummary` and `PushSummaryDeps.Threshold`, in the push summary section of internal/dobbyengine/doc.go and in the `push_notice_after_min` comment of internal/fabricengine/template.yaml that a standing refused push is not held back by a wake. doc.go is at the 1000-line cap, so reword its existing lines without adding one. In TestPushSummary, extend the existing subtest `ARefusedTargetBlocksTheAllClearUntilItsEntryIsDropped`: before `h.tickAt(10, 1)`, write with `UpdateState` a sleep that ends 5 minutes after `h.start`, so the tick at 10 minutes posts only when the refusal lifts the hold."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/pushsummary.go:154
    summary: "Sleeps that follow each other closer than the threshold hold the push summary back without limit, though the Goal counts the threshold in awake time; a push owed over many awake hours is then never reported."
    fix: "In `summarisePushes`, let the wake condition hold the post only while `pauserecord.AwakeSince(period.Since, now, record.Sleeps) < 2*threshold`. An unposted period is normally under one threshold of awake time at the sleep, so one wake still gives the pushers the whole threshold, and repeated sleeps delay the post to at most two thresholds of awake time. Combine it with the refused-push exemption of F1 in one condition, and name the bound in the comment of `pushSummary`."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/wait.go:119
    summary: "While a hand-on is being retried, a held-turn notice of the asker is still mailed ahead of the question: `answeredQuestionOf` skips an entry whose `HandOn` is set, and `Tick` reads the mailbox before it settles the answerers, so the orch gets the pair the Goal removes and relayengine/doc.go says never comes."
    fix: "In internal/relayengine/wait.go, drop the `entry.HandOn == \"\"` condition from `answeredQuestionOf`, whose only caller is `batchHeldNotice`, and replace its comment line `A question whose hand-on to the orch has begun has no answerer working on it.` with one saying that a question still being handed on counts too. Reword the reason passed to `recordBatched` for this branch so it also fits a hand-on, such as `its question #%d is with an answerer or on its way to the orch`. Adjust the matching sentence in the comment of `batchHeldNotice`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/pauserecord/sleep.go:68
    summary: "`WokeWithin` counts a sleep that ends after `now` as a recent wake, so a wall clock that ran ahead when the sleep was recorded and was then set back holds both notices for the whole correction plus the grace."
    fix: "In `WokeWithin`, also require that the sleep has ended: `return !sleep.End.After(now) && now.Sub(sleep.End) < grace`. The dobby records a sleep as ending at the tick's own `now`, so the first tick after a wake still counts."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/pusher.go:372
    summary: "`wokeRecently` now reads its grace through `pushTimingOf`, whose warnings speak for the pusher: with an unreadable fabric config a landing logs that it is pushing on the default timing, while in fact its grace is zero and the notice is not held back."
    fix: "In `pushTimingOf` in internal/loomcli/pusher.go, make both warnings neutral about the caller: open them with `loomcli: ` in place of `loom pusher: `, and word the load failure as `loomcli: the fabric config is not loaded, so its push timing counts as unset`. In `wokeRecently` in internal/loomcli/landingnotice.go, extend the last comment sentence so it says that a threshold that cannot be read counts as no grace."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/config.go:28
    summary: "The comments on `PushNoticeAfterKey` and `PushTiming.NoticeAfter` still give only the time a push stays owed, while template.yaml now says the value is counted again from each wake and is also the grace of a landing gate's notice."
    fix: "In internal/fabricengine/config.go, extend the comment of `PushNoticeAfterKey` and that of the `NoticeAfter` field with one sentence each: a wake of the machine starts the time again, and a notice of a landing gate that judged no code waits as long after a wake."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/state.go:30
    summary: "The comment on `State.Sleeps` says the intervals are for the idle clocks of the runs the dobby drives, while the push summary and a landing's outage notice now read them too."
    fix: "Change the comment to `// Sleeps are the sleep intervals dobby saw, those that ended within the retention.`, dropping the purpose clause."
---

### [MEDIUM] A wake holds back a refused push

**Location:** `internal/dobbyengine/pushsummary.go:154`

**Issue:** The Goal closes with "A question, a halt and a refused push still reach the orch at once."
The push summary is what reports a refused push: `dobbyengine/doc.go` says a failed push sends no mail of its own, and `owedLine` lists the refusal with its way forward.
No retry clears a refusal, as the comment of `runpusher.TargetRefused` says, so the time given to the pushers gains nothing for it.
Take a push refused at 22:10, with the machine asleep from 22:20 to 09:30 and the default threshold of 30 minutes.
Before the diff the first tick after the wake reported it; now it is reported at 10:00.
The wait of one threshold with no sleep is older than the diff, and this finding leaves it as it is.

### [LOW] Repeated sleeps postpone the summary without limit

**Location:** `internal/dobbyengine/pushsummary.go:154`

**Issue:** `WokeWithin` is true for any sleep that ended within the threshold, and each new sleep starts the wait again.
A machine that sleeps after every 25 awake minutes never reports a push that stays owed.
The restart itself serves the Goal's "so a wake gives the pushers the whole threshold to catch up", so only the missing bound is the defect.

### [LOW] A retried hand-on still brings both mails

**Location:** `internal/relayengine/wait.go:119`

**Issue:** `startHandOn` stores `HandOn` before it dispatches the question.
When the dispatch fails, the entry stays for the next tick.
That tick reads the mailbox first, and a held-turn notice read there finds no answerer at work, so it is mailed.
`settleAnswerers` then sends the question.
The condition is older than the diff, but the new text in `relayengine/doc.go` and `docs/overview.md` says the notice never goes to the orch.

### [LOW] A sleep that ends in the future counts as a recent wake

**Location:** `internal/pauserecord/sleep.go:68`

**Issue:** `SleepWatch.Observe` records any forward jump of the wall clock as a sleep ending at the new reading.
Once the clock is set back, `now.Sub(sleep.End)` is negative and so below every grace.
The summary and the outage notice then wait until the wrong time has passed, plus the grace.

### [LOW] The warning of an unreadable threshold speaks for the pusher

**Location:** `internal/loomcli/pusher.go:372`

**Issue:** `pushTimingOf` had one caller, the pusher, and its messages say so.
A landing that calls it logs "loom pusher: fabric config not loaded, pushing on the default timing".
It pushes nothing there, and the zero timing means that no wake counts as recent.
The other failure branches of `wokeRecently` name their real consequence.

### [NIT] Two comments on the threshold miss its new meaning

**Location:** `internal/fabricengine/config.go:28`

**Issue:** `template.yaml` was updated for the restart at a wake and for the landing gate's notice.
The comments on `PushNoticeAfterKey` and `PushTiming.NoticeAfter` describe the same value and were not.

### [NIT] The comment on the recorded sleeps names an outdated purpose

**Location:** `internal/dobbyengine/state.go:30`

**Issue:** The comment gives the idle clocks of driven runs as the purpose of `Sleeps`.
The push summary and `wokeRecently` read the field as well.

## Focus questions settled

- **Sleep recording order:** not a defect.
  `tick` writes the sleeps the watch saw into the state record before it calls `pushSummary`, which reads the record again.
  Sleeps are trimmed only after `pauserecord.Retention`.
- **Push threshold semantics:** the restart at the wake meets the Goal's purpose clause; F1 and F2 cover where it goes too far.
- **`gateUntilJudged` exits:** no exit loses a notice the orch needs.
  A gate that then passes or a run that joins ends the outage, a cancelled pause ends the process, and a lost lock halts the row, which is reported as a halt.
  The `Root-Cause:` trailer of 461ce41df names the old timing correctly.
- **`wokeRecently`:** it reads the prime's dobby record of this machine at call time.
  A dobby that does not run leaves the record without the sleep, and the notice then goes out as with no wake.
  Reusing the push notice threshold is what the Goal's "the same grace" asks.
- **The relay's two mails:** F3 is the one path left while an answerer's entry stands.
  An answerer ended with no hand-on dropped the notice before the diff too.
- **Docs against code:** the removed line "The step lands nothing by itself" loses nothing, since the bullets above it say that `Deps.Land` writes a request the beam's pawl run consumes.
- **Tests:** the changed cases still check what their names and comments say.
  The tier0 tests of `dobbyengine`, `relayengine`, `landingshed` and `pauserecord` pass on this tree: 2119 passed, 5 skipped, 0 failed.

## Rejected

- The outage notice waits for the first pause also with no sleep (code-scope): the Goal asks to check the post's timing first, and a sleep that broke the call is on record only after a later dobby tick, so the grace needs a read after the pause.
- The read after the pause can miss a wake that falls within the pause (code-correctness): it needs an outage that began less than two minutes before the sleep and a pause that ends before the dobby's next tick, and it costs one notice that asks for nothing.
- The threshold restarts at the wake in place of counting awake time (code-scope): the Goal's own clause asks for the whole threshold after a wake; the unbounded case is F2 and the refused push is F1.
