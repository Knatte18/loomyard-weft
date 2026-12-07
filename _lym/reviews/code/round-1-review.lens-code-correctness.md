```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes against concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `relay` (relay.go): the reply arrives, the original is still held, and the reply posts. `startWait(asker, run, now)` runs, then `removeForward`. If `removeForward` fails, the next tick reads the original as settled and drops the reply, so the wait stays started. Correct.
- `relay`, dropped branches (original settled, moved or gone; creel refuses the reply): no wait starts. Correct.
- `relayAnswer` (answerer.go): the answerer's verdict passes at lym and the reply posts, so `startWait` runs. A refused reply hands the question on to the orch and starts no wait. Correct.
- `startWait`: a nil `Waits` map is made. A failed write is only logged, and the agent's notices then go to the orch. Correct.
- `endWait`: a sender with no wait writes nothing; one with a wait is deleted. A failed read or write returns an error, so the mailbox read is retried. Correct.
- `forwardPost`, agent post or question: `endWait(From)` runs and the item is dispatched as before. Correct.
- `forwardPost`, held notice signed `ly:LOOM` whose `Agent ly:x:darn` has a wait 30 minutes old: the notice is batched and its id marked sent. Correct.
- `forwardPost`, `markSent` fails after `batchHeldNotice` succeeds: the whole read is redone. The id is not in `Sent`, so the notice is batched again and a second batched hub event is recorded. Not correct (LOW finding below).
- `batchHeldNotice`, sender not a program: not batched. Correct.
- `batchHeldNotice`, held notice with a run-level autonomy of off: still batched, because no level is read. Not correct (finding below).
- `batchHeldNotice`, notice at exactly `AnsweredAt + 1h`: not batched and mailed directly. The same tick's `releaseWaits` then also mails the older batched notice. Not correct (finding below).
- `batchHeldNotice`, write fails: the error is returned and the mailbox read retried. Correct.
- `HeldNoticeAgent`:
  - A real journal line (#6648) yields `ly:pyt-septim-farm-trial:darn`, which equals the asker in #6643's `from`. Correct.
  - A line without the closing sentence, the skill-load hold line, or a dialog notice yields false. Only `holdNotice` carries the phrase. Correct.
  - A line that has the phrase but no `"Agent "` before it, or an empty strand name, yields false. Correct.
- `releaseWaits`:
  - No waits: returns nil. A failed read returns the error. Correct.
  - Run left the dobby: the wait is deleted without mailing. Correct.
  - Bound reached with a batched notice: `mailBatched`, then delete. If the mail fails, the wait is kept for the next tick. If the delete fails after the mail succeeded, the next tick mails the notice again. That is a duplicate mail on a write failure; LOW, not filed separately.
  - `Runs` nil: the listing counts as unknown and no wait is dropped as gone. Correct.
- `mailBatched`: an empty `Orch` falls back to `deps.Orch()`, and with none recorded it returns `ErrNoOrchStrand` and the wait is kept. An empty `Run` reads the dobby's own level. Correct.
- `offer`: no orch recorded returns an error. A failed board open or read returns an error and records nothing. A task released after the plan read is dropped, with an event, and the `!mailed` branch leaves it out of `standing`. A failed `dispatch` returns `(true, err)` and the caller handles the error first. Correct.
- `offer`, project offer with one of two draft members released between the reads: `namesDraft` is true, so the offer is mailed. Its line comes from the first read and names the released member as a draft member. Not correct (finding below).
- `nudgeTakesIdle` against `chaseStall`, `nudgeFirst` and `readRunningStalls`:
  - Level read fails, or a seam is nil: false, and the notice goes on. Correct.
  - No agent read: false, which matches `nudgeFirst` needing `rowAgents`. Correct.
  - `declaredWait` read fails: false, and the notice goes on. Correct.
  - Run is running, not parked, no cancel: the same filter `knockOffs` applies. Pause covered: no finding in either path. Correct.
  - The visit's one nudge is already handed on: the idle stall's chase goes straight to a piecer with the old outcome. The nudge went unheeded, so this matches the entry. Correct.
  - Idle stall covered by an overrun stall chased at the same place: the idle stall is never chased. The overrun chase already went to a piecer or the orch. Acceptable.
- `runNotice`, quiet notice suppressed: the key is kept and saved with the memory, and the notice is not raised again in that episode.
  - Level falls from full to off later in the episode: `knockOffs` chases nothing at off, and the quiet notice will not fire again. The orch never hears of the idle run. Not correct (LOW finding below).
  - Level falls to halts: the chase is lym's, so the orch gets the chase line. Correct.
- `recordDelivered`, empty delivery: same event as before. Correct.

**Findings**

1. **MEDIUM, design.** `internal/autonomyengine/wait.go:84-106` (`batchHeldNotice`), called from `mailbox.go:143`. The module batches a held-turn notice without reading the run's level, so it holds the notice from the orch at any level. The overview's rule "At `off` it still drains its mailbox, each item going to the orch" (docs/overview.md around line 2334) is broken for a notice that reaches the mailbox after the run's level was lowered to off, or one handled at off. `forwardPost` reads no level before batching (mailbox.go:140-151), and nothing in wait.go asks `stopclass`.

2. **MEDIUM, design.** `internal/autonomyengine/release.go:243-257` (`offer`). The second board read only decides whether to drop the offer. The line still comes from `offerLine(unit, bySlug)` built from the first read, and the caller stores the first read's fingerprint (release.go:205, 220). A project offer whose member was released between the reads goes out naming that member as a draft. That is the entry's symptom: an offer naming a task that is no longer a draft. The next tick sees a changed fingerprint and mails the project again.

3. **LOW, design.** `internal/autonomyengine/wait.go:94` together with `wait.go:123-133`. A held notice handled at or after `AnsweredAt + heldWaitBound`, before that tick's `releaseWaits`, is mailed directly (wait.go:94 returns false). `releaseWaits` then mails the older batched notice of the same wait. The orch gets two run posts for one agent, the first of them stale. The Tick order is at mailbox.go:32-37.

4. **LOW, design.** `internal/dobbyengine/runnotice.go:282-286`. A quiet notice left to the nudge keeps its episode key even when the run's level is later lowered to off. At off, `knockOffs` keeps no memory and chases nothing (knockoff.go:328-333), so the idle episode reaches neither a piecer nor the orch. Before this change, the episode's quiet notice would have gone out.

5. **LOW, design.** `internal/autonomyengine/mailbox.go:148-149` with `wait.go:96-104`. When `markSent` fails after a successful batch, the redone read batches the notice again and records a second batched `lym-settle` event, so the batched report lists the notice twice.

**Tool calls**

1. Searched `internal/shuttleengine` for the hold phrase, and `piecer.go` for `piecerStallKinds`. My context lacked whether any other shuttle notice carries the phrase, and whether idle stalls go to a piecer.

I created no throwaway repositories.
