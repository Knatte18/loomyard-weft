```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the code the diff changes. Read-only; nothing was changed and no tests were run.

**Functions and branches run**

`stopclass.Settle` / `RepeatingStop` / `landingrerun` / `hubview.haltKind`
- Halt counts 0, 2 and 3; operator-only class; unlimited bound; empty class: correct.

`slackcli/hook.go`
- `promptLine`, operator present: correct.
- `promptLine`, typed prompt with origin Machine, Remote or Pending: correct.
- `promptLine`, `[creel]` prompt with no undecided prompt: correct.
- `promptLine`, undecided then Remote, followed by a new typed prompt: correct.
- `promptLine`, undecided prompt with the hook outside the orch's pane: **wrong (F4)**.
- `markUndecided` failure at prompt or turn end: reported and logged, away stays on: correct.
- `settleAtTurnEnd`, Remote, Machine or Pending: correct on its own.
- `settleAtTurnEnd`, Slack message arriving during the undecided turn: **wrong (F1)**.
- `settleAtTurnEnd`, mail post fails after the write: state kept, error logged: correct.
- `replyHook`, slack button off with an undecided prompt: settled before the button check: correct.

`slackengine/away.go`
- `WriteAway`, change: clears `Undecided`: correct.
- `WriteAway`, repeat (`On` already true): keeps `Undecided`: **wrong (F1)**.
- `MarkUndecided`, state already off, or orch missing from the file: harmless, since the next change clears it.

`claudeengine/promptorigin.go`
- No bridge variable, empty id, bad payload: Machine, as intended.
- Empty transcript, half-written last line, tool result carrying the id: Pending or skipped: correct.
- Transcript file not there yet: **F7**.

`dobbyengine/orchsilence.go`
- `nextOrchSilence`, down with zero or recorded `Since`: correct.
- `nextOrchSilence`, live with nothing unread, and unread older or newer than the post: correct.
- `nextOrchSilence`, live-unread then down: state correct, text **wrong (F6)**.
- `nextOrchSilence`, one mail that stays unread: **wrong (F3)**.
- `readOrchSilence`, nil seam, no chased stall, read error: correct.
- `postOrchSilence`, not due, Slack failure (still due for the next stall), success: correct.
- `saveOrchSilence` failure: at most one repeated post, as documented.

`dobbyengine/knockoff.go`
- `knockOffRun`, postable halt, first and later tick, Slack failure: correct.
- `knockOffRun`, uncovered run at a non-postable halt: posts dropped: correct.
- `knockOffRun`, covered run that is not postable: **wrong (F2)**.
- `postDue` with 1, 2 and 3 chases; `nextChaseMove` held, first and chased; piecer in flight: correct.
- `chaseStall`, no orch strand: chases still count up to the post: correct.

`dobbyengine/chaseline.go`
- `stallPostLine`, each stall kind, idle and pause included: correct.

`dobbyengine/actionreports.go`
- `reportActions` / `tellAction`, done, failed, draft, key change, action gone, close failure: retried: correct.
- `FileNote` failure: slug kept in memory and reused: correct.
- `keepActionTold` failure after a filed note: **wrong (F8)**.

`beamcli/dobbycreel.go` `dobbyOrchReading`
- Each call failing, orch not live, no strand recorded: correct.

`creelengine.UnreadSince`
- No mail, several mails: returns what it documents. The way it is used is F3.

`relayengine/held.go`, `usernote.go`
- `holdOperatorHalt`, status unread, hold fails, hold refused, repeated notice: correct.
- `holdOperatorHalt`, relay record not readable or writable: **wrong (F5)**.
- `payNote` / `retryHeld` with no step: falls back to the hand-back's words: correct.
- `FileUserNote` / `CloseUserNote`, standing, absent, verb error: correct.

`waitreminder.go`
- No waits, interval boundary, present operator: correct. It inherits F2's stale posts.

**Findings**

**F1. MEDIUM, design. `internal/slackengine/away.go#WriteAway`**
- Summary: a Slack message sent during a turn whose prompt is undecided no longer keeps the operator away. The turn's end marks them present and drops the reply.
- Case:
  1. The operator is away with Remote Control connected and types a line at the machine. Its origin is Pending, so `Undecided=p1` and `On` stays true.
  2. They leave and write in Slack during the turn. `awayOnOperatorMessage` calls `WriteAway(on=true)`. `On` is already true, so it returns early and `p1` stays.
  3. At turn end `p1` reads Machine. `settleAtTurnEnd` writes present, dated at the turn's end, and `replyHook` returns before `latestUnanswered`.
- Result: the later evidence of being away is overridden, and the answer to the Slack message is never posted. Reminders and away lines stop.
- Before the diff, the typed line ended the away at once and the Slack message set it again.
- Fix direction: an away write for a new message or command should clear `Undecided` even when `On` is already true. Check every `WriteAway(on=true)` caller first.
- Evidence: `away.go` `WriteAway` (`if stored.On == on { return }`); `internal/slackengine/inbound.go#awayOnOperatorMessage`; `internal/slackcli/hook.go` `replyHook` (`err != nil || ended`).

**F2. MEDIUM, design. `internal/dobbyengine/knockoff.go#knockOffRun`**
- Summary: a run under a pause or hold keeps its knock-off post after it has left the halt, so the operator is still reminded of a settled halt.
- Case:
  1. An owner halt X is posted, and the relay holds the run, so `pause.Covered` is true.
  2. The run leaves X while the hold stands. `haltKey` is `""` or a non-postable halt's key, so `postable` is false.
  3. `next` came from `holdKnockOffs`, which copies every recorded post. `openPosts` now runs only inside `if postable`, so X stays.
- Result: `openKnockOffs` reminds of X every interval until the hold is lifted.
- The old code ran `openPosts` on every path. The function's own comment says a post stays "until the run leaves the halt".
- The same path keeps an `operator-step` post recorded by the older binary. The relay holds those runs, so after an upgrade the operator is still reminded of a step at the machine.
- Fix direction: always filter by the current halt, and clear the posts when it is not postable.
- Evidence: `knockoff.go:374-378` and `:422`; the diff's removed line `next.Posts = openPosts(recorded.Posts, next.Stalls, haltKey)`.

**F3. MEDIUM, design. `internal/dobbyengine/orchsilence.go#nextOrchSilence`**
- Summary: one mail the orch never reads makes an answering orch count as silent, and then hides a real silence.
- Case:
  1. A mail longer than one hook field is not handed over by the hooks and stays unread until the orch runs `lym creel read`.
  2. `UnreadSince` returns that mail's time, however many chases the orch reads and answers.
  3. Once a stall is past its second chase, a post says the orch "has left its mail unread".
  4. `Since` never moves past `PostedAt`, so if the orch later stops answering, `postDue` stays false and nothing is posted.
- Fix direction: judge silence by the chases themselves, or by whether the orch has read any mail since the oldest unread one.
- Evidence: `orchsilence.go` `nextOrchSilence`; `internal/creelengine/unreadsince.go:12`; `internal/creelengine/flags.go:25` with `verbs.go:26` (`lineOverHookField`).

**F4. LOW, design. `internal/slackcli/hook.go#promptLine`**
- Summary: an undecided prompt is settled before the pane check, so a hook process outside the orch's pane can end the away.
- Case: `Undecided=p1`, and a process that claims the strand from another pane submits a prompt. `origin(p1)` is read from that process's own transcript, which lacks `p1`. The result is Pending or Machine, so `endAway` runs. The check that refuses such a process comes later.
- Fix direction: run the pane check before settling `Undecided`.
- Evidence: `hook.go` `promptLine`, the `away.Undecided` block above the `callerPane` check.

**F5. MEDIUM, design. `internal/relayengine/held.go#holdOperatorHalt`**
- Summary: when the relay record does not read or write, an operator-step halt reaches the operator by no channel, and nothing retries it.
- Case:
  1. `readRecord` or the first `putHeld` fails. The function logs and returns false, with no hold, no note and nothing recorded as owed.
  2. `dispatch` still mails the notice. Its rules tell the orch that lym has already told the operator of a `settle: operator` halt, so it should post and file nothing.
  3. The dobby no longer posts this class, and a halt with an operator verdict is not a chased stall.
- Before the diff, the dobby's Slack post was an independent second channel.
- Fix direction: return the error from the hand-over so it is retried, or have the dobby own a fallback.
- Evidence: `held.go` `holdOperatorHalt` (both `return false` branches); `knockoff.go:374`; `contracts/stencils/autonomy/autonomy-kind-run-notice.md:13`.

**F6. LOW, design. `internal/dobbyengine/orchsilence.go#silenceText`**
- Summary: the post for a down orch can give a wrong time for when it stopped.
- Case: a live orch has mail unread since 10:00, and goes down at 10:30 before any post. `nextOrchSilence` keeps `Since=10:00`, and the post says the orch "has not been running since 10:00".
- Fix direction: word it as not answering since that time, or record the first sight of the orch down separately.
- Evidence: `orchsilence.go` `nextOrchSilence` (`return recorded`) and `silenceText`.

**F7. LOW, design. `internal/shuttleengine/claudeengine/promptorigin.go#PromptOrigin`**
- Summary: a transcript file that does not exist yet reads as Machine instead of Pending.
- Case: a Remote Control message is the first prompt of a session whose transcript is not written yet. `os.Open` returns not-exist, so the origin is Machine and the away ends at once. An existing file that lacks the message gives Pending and is decided at turn end.
- I did not establish whether Claude Code ever runs the hook before creating the file. The record's "when the mark cannot be read, the hook does as today" may also cover this.
- Evidence: `promptorigin.go`, the `os.Open` error branch.

**F8. LOW, design. `internal/dobbyengine/actionreports.go#reportActions`**
- Summary: a user note filed just before a failed state write is orphaned and filed a second time.
- Case: `tellAction` files `…-told-&lt;t1&gt;`, then `keepActionTold` fails or the dobby dies. The next tick has no memory of it, builds `…-told-&lt;t2&gt;` and files another note. Nothing ever closes the first one. The orch line is repeated too.
- Fix direction: record the slug before filing, as the relay does for a held halt.
- Evidence: `actionreports.go` `tellAction` (slug from `now.Unix()`) and the `keepActionTold` call after it.

**Tool calls (4)**
1. `hook.go`, `away.go`, `promptorigin.go`, `unreadsince.go`, `usernote.go`: my context held only summaries of them, not the bodies.
2. `knockoff.go`, the run and chase code: same reason.
3. `dobbycreel.go`, `held.go`, `actionengine/report.go` and the `unread-since` call sites: summaries only, and the report builder had not been read.
4. The diff's `Posts` lines in `knockoff.go`, `lineOverHookField` and `openPosts`: needed the behaviour before the diff, and which mail the hooks cannot hand over.

No throwaway repository was created.
