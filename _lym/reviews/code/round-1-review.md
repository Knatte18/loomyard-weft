---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/mailbox.go#dropFailedMessage
    summary: A dropped message is handled again on the next read whenever a later message in the same read fails, so it is dropped again with another hub event or sent after the event reported it dropped.
    fix: "In internal/autonomyengine/relay.go add a relayRecord field `Dropped []int64` (json `dropped,omitempty`), documented as the ids of mailbox messages the module dropped whose read is not yet acknowledged. In mailbox.go dropFailedMessage, before returning nil on a drop, append message.ID to record.Dropped through m.updateRecord, and return that update's error if it fails (so nothing is reported dropped that a later read would retry). In readMailbox pass the record's Dropped ids to handleMessage beside Sent, and in handleMessage return nil for a message whose id is in Dropped, as it does for Sent. In readMailbox's acknowledged-read update prune Dropped by `handled` the same way Sent is pruned. Update the readMailbox and relayRecord doc comments and the doc.go paragraph to say a dropped message is skipped by later reads until its read is acknowledged. In module_test.go TestModule_DropsAMailboxMessageThatKeepsFailing add a row: with no orch recorded, post a message with no fallback, then a post whose forward fails (forwards directory replaced by a file); tick once (expect an error), restore the orch and the forwards directory, tick again; assert exactly one hub event `dropped <asker>'s message #<id>` for the first message and no forward line for it in the orch's mail."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/mailbox.go#dropFailedMessage
    summary: A drop leaves the asker waiting with nothing to end it, a dropped orch reply keeping its Forwards entry and its original marked held forever, and a dropped question staying open forever.
    fix: "In dropFailedMessage, on a drop: (a) for a reply (message.ReplyTo != 0) whose forward has an entry in record.Forwards, end the entry through settleOriginal(ctx, message.ReplyTo, entry, <why naming the drop>, \"\"), which settles the original unanswered and removes the entry; (b) for a question (message.ExpectReply and message.ReplyTo == 0), call m.deps.Creel.SettleUnanswered(message.ID), which per creelengine chase.go SettleUnanswered ends the asker's wait. dropFailedMessage needs ctx for (a); pass it from readMailbox. A settle failure is joined into the returned error so the read ends and the drop is retried. Add one assertion to the F1 row or the existing test that the dropped question no longer stands open (w.isOpenQuestion(id) == false)."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/autonomyengine/mailbox.go#maxMessageAttempts
    summary: The bound is counted per message, so several messages failing under one shared cause hold the read for 2N+1 reads, and two such messages at the one-minute idle cadence already let the tick record go stale.
    fix: "Replace the per-message count with one count of consecutive failed reads in the relay record (e.g. `FailedReads int`, json `failed_reads,omitempty`, replacing Attempts): dropFailedMessage takes attempt = record.FailedReads+1 for whichever message fails, increments FailedReads when it ends the read, and readMailbox resets it to 0 on an acknowledged read. A failure on the maxMessageAttempts'th consecutive failed read then drops the failing message and every later failing message in the same read, so the read is acknowledged within maxMessageAttempts reads whatever the number of failing messages. Update the maxMessageAttempts, relayRecord and doc.go comments to state the bound per read. The existing test's first scenario keeps its behaviour; add a second blocked post behind the first in that scenario and assert the third tick succeeds and records a drop event for both."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/mailbox.go#failsEveryRetry
    summary: failsEveryRetry classes transient faults as permanent, since creel's client turns every daemon-side failure into a refusal and the Orch seam answers not recorded when the orch route fails to resolve, so a momentary fault drops the message at once.
    fix: "Count ErrNoOrchStrand and creel refusals against the bound like any other failure instead of dropping at once: delete failsEveryRetry and the `!failsEveryRetry(handleErr) &&` term in dropFailedMessage, so every failure drops on the maxMessageAttempts'th read. Drop the dobbyengine import from mailbox.go if nothing else uses it (forwardPost's ErrNoOrchStrand wrap still does, so it stays). Update the dropFailedMessage comment and the doc.go paragraph's second sentence, and change TestModule_DropsAMailboxMessageThatKeepsFailing's no-orch scenario to expect two failed ticks before the drop. Unverified: that no caller relies on the immediate drop; none was found in the package."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/autonomyengine/mailbox.go:53
    summary: "The maxMessageAttempts comment, the doc.go paragraph and the summary claim a dobby ticks at least once a minute so the module stays fresh, but loop.go's wait is max(min(2*wait, idleCeiling), probe, wakeFloor): above a 100-second notice_probe_s three reads pass StaleAfter, and after event wakes they span about three seconds; paths.go's StaleAfter comment is left stating the old threshold."
    fix: "In mailbox.go's maxMessageAttempts comment state the cadence as loop.go has it: ticks come at most max(notice_probe_s, one minute) apart and may come one second apart after a wake, so the bound holds the module fresh only while maxMessageAttempts times that gap stays under StaleAfter. In paths.go's StaleAfter comment replace `unless a hub sets notice_probe_s to StaleAfter or more` with the threshold a failing message now sets (StaleAfter divided by maxMessageAttempts) and name the effect. In doc.go drop `few enough that the module stays fresh` or qualify it the same way. In _lym/landing/summary.md correct the Design decisions bullets: the reads may span seconds, so the claim that a momentary fault costs no mail does not hold, and three reads stay under StaleAfter only at a notice_probe_s under 100 seconds."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/mailbox.go#forwardPost
    summary: A failure after the message already went out (addForward after Ask, markSent after dispatch) is retried as if nothing was sent, re-asking the orch each time, and on the last attempt is reported as a dropped message although the orch holds it.
    fix: "In forwardPost wrap a markSent failure that follows a successful dispatch, and in send wrap an addForward failure that follows a successful Ask, in a package-level sentinel `errSentUnrecorded`; in dropFailedMessage word the hub event for such an error as `sent on <sender>'s message #<id> but could not record it` instead of `dropped`. Unverified: whether re-asking on retry should be avoided altogether; that needs the forward id kept across reads and is left out of this fix."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/mailbox.go:112
    summary: The drop event is filed under message.Run, which is empty for a post with no run tag, while forwardPost derives the slug from the sender in that case.
    fix: "In dropFailedMessage compute slug := message.Run, and when it is empty slug = agentname.TaskSlug(message.From), as forwardPost does at mailbox.go:178-180; pass slug to m.record."
---

### [BLOCKING] A dropped message is handled again by the next read

**Location:** `internal/autonomyengine/mailbox.go#dropFailedMessage`

**Issue:** `dropFailedMessage` records nothing on a drop: an immediate drop stores no count, and a bounded drop leaves the count at `maxMessageAttempts-1`.
When a later message in the same read fails and ends it, `ReadAll` releases the whole read unacknowledged (`module.go:20`), so the next read hands the dropped message to `handleMessage` again.
It is not in `Sent`, so `forwardPost` runs again: with the cause still there it is dropped again with a second hub event, and with the cause cleared it goes out after its hub event said it was dropped.
`TestModule_DropsAMailboxMessageThatKeepsFailing` covers a bounded drop of a lone message and an immediate drop followed by a message that succeeds; it never drives a drop followed by a later failure in the same read, a creel refusal, a dropped reply or the clearing of `Attempts`, and no assertion would fail if `Attempts` were never cleared.

### [MEDIUM] A drop leaves the asker waiting

**Location:** `internal/autonomyengine/mailbox.go#dropFailedMessage`

**Issue:** A dropped orch reply keeps its `Forwards` entry; `markHeld` (`mailbox.go:218-237`) keeps marking the original tended, so creel's fallback sweep never moves it, and `settleForward` (`relay.go:242-274`) leaves an answered forward of a held original alone, so nothing ends the entry before the run leaves the dobby.
A question dropped for `ErrNoOrchStrand` never carries a fallback, since `forwardPost` reaches that error only when `message.Fallback` is empty; it stays an open question held by a program, which creel neither chases (`chase.go:73-75`) nor sweeps (`fallback.go` `isFallbackCandidate`).
The hub event is the only trace, and the asker waits with no answer and no unanswered settlement.

### [MEDIUM] The bound is per message, not per read

**Location:** `internal/autonomyengine/mailbox.go#maxMessageAttempts`

**Issue:** Under one shared cause, such as an unwritable forwards directory, the first message is dropped on read 3 and the second message then fails on that read for its first count.
Each further message adds two reads, so N messages hold the read for 2N+1 reads (and, with F1 unfixed, re-drop the earlier ones each time).
At the one-minute idle cadence two messages take five minutes, which is `StaleAfter`, so the module reads as down: the harm the goal's fix is there to remove.

### [MEDIUM] Transient faults are classed as permanent

**Location:** `internal/autonomyengine/mailbox.go#failsEveryRetry`

**Issue:** creel's client maps every `!resp.OK` answer to a `daemonRefusal` (`creelengine/client.go:292-299`), including daemon-side store failures such as a failed strands read (`pool.go:234`) or a failed journal append.
The production `Deps.Orch` answers not recorded when `orchroute.From` returns an error (`beamcli/dobbyautonomy.go:58-64`), and also while the orch is not live.
Each of these drops the message on its first failure, against the goal's call to abort the read on a transient error.

### [MEDIUM] The cadence claims do not match the dobby loop

**Location:** `internal/autonomyengine/mailbox.go:53`

**Issue:** `loop.go:809-813` waits `max(nextWait(...), probe, wakeFloor)`, and `nextWait` caps at `idleCeiling`, one minute; a wake event cuts a sleep short down to `wakeFloor`, one second (`wake.go:30-33`).
So the gap between reads reaches `notice_probe_s` whenever that exceeds a minute, and three failed reads pass `StaleAfter` once it exceeds 100 seconds; `paths.go:19-22` still says a module stays fresh unless `notice_probe_s` reaches `StaleAfter`.
At the short end three reads can fail within seconds, so the summary's claim that a momentary fault costs no mail does not follow.

### [LOW] A failure after the send is reported as a drop

**Location:** `internal/autonomyengine/mailbox.go#forwardPost`

**Issue:** When `addForward` fails after `Ask` succeeded (`module.go` `send`), each retry asks the orch again, leaving forwards with no relay entry whose answers `handleReply` later drops; on the third read the hub event says the message was dropped although the orch holds it.
A `markSent` failure after a successful dispatch does the same.

### [LOW] The drop event misses the run slug of an untagged post

**Location:** `internal/autonomyengine/mailbox.go:112`

**Issue:** `forwardPost` falls back to `agentname.TaskSlug(message.From)` when `message.Run` is empty, but the drop event uses `message.Run` alone, so it is filed under no entry.

## Rejected

- code-scope lens: no findings; every change traces to the goal, and I agree.
- A stale `Attempts` entry kept across a read with no unread mail (the handler never runs, so `counted` stays false): ids are unique, so the count harms nothing.
- The `two-way` door call: the new `attempts` key goes through `internal/state` and an older binary ignores it, and a revert restores the old read; the mail a drop discards is the behaviour the goal asks for, not a data migration.
- The `Root-Cause:` trailer: it names the defect the diff changes, the unbounded first-error return in `readMailbox`.
