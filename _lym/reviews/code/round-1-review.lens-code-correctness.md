```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function or branch the diff adds or changes against one concrete input and recorded whether it comes out correct.

## Functions and branches run

1. **`senderTented`** (`creelengine/tenting.go:80`).
   - Off Linux: false. Correct.
   - Namespace read fails: tented. Correct.
   - Other namespace: tented. Correct.
   - Strand, seam nil: untented. Strand, switch error: tented. Strand, switch on/off: on/off. Correct.
   - Program in no pane, listing readable: untented. Correct.
   - Program in no pane, listing unreadable: `resolveSender` already refused this, so the branch never runs. Harmless.
   - Program in an orch pane with an unreadable record: tented. Correct.
2. **`judgeReceiver`**:
   - Listed strand whose record errors: untented. Correct.
   - Unlisted `&lt;sn&gt;:orch`: judged through the seam. Correct.
   - Program name: no strand. Correct.
3. **`refuseTentedReceiver` / `checkLocalSend`**:
   - Tented strand to untented strand: refused. Correct.
   - Tented strand to a hub program: passes. Correct.
   - Tented strand to SLACK: relay check, then spend. The spend comes before the post is stored. **Defect (F2).**
4. **`spendSlackBudget`**:
   - 6 bytes, then 5 against a limit of 10: second refused, first-of-day sentinel. Correct.
   - Then 4 bytes passes, then 1 byte is refused with the repeat sentinel. Correct.
   - Next day resets. Correct.
   - Limit 0 refuses everything. Acceptable.
   - Config read error: refused, "nothing was posted". Correct.
5. **`relayReplyCheck` → `checkLocalSend`**:
   - Reply to a machine message: the receiver is a machine address, so nothing is counted here and `replyAcrossMachinesLocked` counts it. Correct, no double count.
   - Reply to SLACK mail by a sender who does not hold it: bytes are spent, then the holder check refuses. **Defect (F2).**
6. **`postMachine` / `replyAcrossMachinesLocked`**: when the journal append fails after the spend, the bytes stay spent. **Defect (F2).**
7. **Inject, interrupt and forward** (`verbs.go:1142`, `forward.go:11`): a tented orch injects into an untented strand's pane. Nothing refuses it. **Defect (F1).**
8. **`Deliver`** (cross-hub):
   - Confirmed tented mail to an untented strand: dropped, answers `tented-receiver`. Correct.
   - Unconfirmed: generic drop. Correct.
   - Tented mail to a hub program: delivered. Correct.
   - Held duplicate: accepted. Correct.
9. **`Confirm`**, mixed versions:
   - New tented sender to an old receiver: the old receiver's confirm omits `tented`, so it answers no and the mail is dropped (fails closed). The sender gets the generic notice without the relaunch way forward.
   - Old sender to a new receiver: untented. Correct.
   - The doc comment's wording is off. **NIT (F7).**
10. **`outboundWorker.attempt`**: refused with `tented-receiver` keeps the raw code, which `noticeReturnedLocked` then words. Correct.
11. **`DeliverMachine`**:
    - Tented mail to an untented orch: drop journaled, error returned. Correct.
    - Re-read of the same Slack message: journaled again, but the bridge passes over the daemon refusal with one notice per episode, so there is no retry loop. Correct.
    - Strand listing fails on tented mail: the error is a daemon refusal to the bridge, which passes over the message, so it is lost. **Minor (F5).**
12. **`reviveRecordingTented` / `recordRevivalTented`**:
    - Tented wrap: marks true. Correct.
    - Switch off: marks false. Correct.
    - No record and every run dir readable: nothing recorded. Correct.
    - No record, and some sibling run dir holds no `run.json` or a corrupt one: `findRunByStrand` returns a not-found error that does not wrap `ErrNoRunRecord`, so an untented revival (switch off included) fails. **Defect (F3).**
13. **`reviveLine`**:
    - Exit or empty line: starts nothing. Correct.
    - Switch on, no tenter: untented. Correct.
    - Refused start: error. Correct.
14. **`LaunchTented`**: absent record reads false with nil error; a corrupt record returns an error. Correct.
15. **`alertTenterBudgets`**:
    - First read: offsets set to the file's size. Correct.
    - Path change: reset. Correct.
    - Offset past the size: that destination rereads from 0. Correct.
    - Button read error: Slack skipped and the error returned. Correct.
    - File shrinks between `Stat` and `ReadAt`: an index out of range panics. **Defect (F4).**
16. **`alertDestination`**:
    - Partial last line: waits. Correct.
    - Non-budget or bad JSON: skipped. Correct.
    - Host kind on the same day: counted and logged. Next day: one line with the count. Correct.
    - Send fails: offset is not advanced. Correct.
    - Slack with no send function: passed over. Correct.
17. **`cutHost`**:
    - 300 ASCII bytes: cut to 253. Correct.
    - Multibyte rune at the cut: the partial rune is dropped. Correct.
    - Control characters: removed. Correct.
18. **`eventsPath`**:
    - `~/x`: home joined with x. Correct.
    - `~` alone: home. Correct.
    - `~user/x`: error. Acceptable.
    - Relative path: error. Missing file or key: "". Correct.
19. **`hubTenterBudget`**: switch off answers "", config error answers `TentingUnreadable`. Correct.
20. **`replyHook`**:
    - Repeat error: silent. First refusal: warns. Correct.
    - The refused flag is hub-wide, so a first refusal that hit another sender silences the orch's warning all day. **Minor (F6).**
21. **`ParseBridgeMessage` and old peers**:
    - Old parser, 5 fields: `tented=1` fails parsing as `reply-to`, so the message is skipped.
    - Old parser, 6 fields: refused.
    - Both fail closed. Correct.
    - New parser, `reply-to` then `tented`: parses. Correct.
22. **`hubTenting.orchTented`**:
    - `repo:orch`: prime worktree. `repo:beam:orch`: the beam's worktree. Correct.
    - No orch state: untented. Correct.

## Findings

**F1 — BLOCKING — design.** `internal/creelengine/verbs.go:1142` (`inject`) and `internal/creelengine/forward.go:11` (`Forward`): the tented-to-untented rule is checked only in `post` and `ReplyWith`, so inject, interrupt-inject and forward bypass it.
- Inject: a tented orch, program or EXTERNAL sender passes `checkMayAct` and types text straight into an untented strand's pane. This is the case D8's Bound says closes: "the orch cannot reply to that worktree's agents".
- Forward: a tented holder can move unread mail written by a tented sender to an untented strand.
- Evidence: `refuseTentedReceiver` and `checkLocalSend` are called only at `verbs.go:202` and `verbs.go:422` (grep). `inject` runs `checkMayAct` at `verbs.go:1159` with no tenting check. `Forward` runs only `checkReceiverLocked` (`forward.go:43`).

**F2 — MEDIUM — design.** `internal/creelengine/tenting.go:179-183` (`checkLocalSend`), `crossmachine.go:539` (`postMachine`) and `replyAcrossMachinesLocked`: the Slack budget is spent before the post is stored, so a post that never goes out keeps its bytes spent.
- The reply path is the worst: `ReplyWith` runs `relayReplyCheck` → `checkLocalSend` → `spendSlackBudget` (`verbs.go:341`, `verbs.go:422`) before its locked holder check and before `validateLine` (`verbs.go:351-388`).
- A tented strand can therefore send `--reply &lt;id-of-any-SLACK-mail&gt;` with a body near the 1 MiB request cap (`maxRequestBytes`). It spends nearly the whole day's budget, is then refused "not yours to reply to", and the orch's Slack replies are refused for the rest of the day.
- In `post`, the bytes also stay spent when `interruptBeforePost` or `storePost` fails afterwards (`verbs.go:202-221`), and in `postMachine` when the journal append fails (`crossmachine.go:539-553`).
- Fix: spend last, after validation and the holder check, or refund on failure.

**F3 — MEDIUM — design.** `internal/shuttleengine/tenter.go` (`recordRevivalTented` and `reviveRecordingTented`'s abort on untented): every untented revival, including in hubs with `shuttle.tenting` off, now fails when the strand has no run record and any sibling run dir under the root lacks a readable `run.json`.
- `findRunByStrand` counts an absent or corrupt `run.json` as unreadable. It then returns a plain error, not `ErrNoRunRecord` (`rundir.go:289-306`).
- `recordRevivalTented` treats only `ErrNoRunRecord` as "records nothing". Any other error aborts the untented revival with "mark the run record ... untented".
- Before the diff, a revival with the switch off never failed. One run directory mid-start, which creates its dir before `run.json`, or one damaged directory, blocks pane revival for strands without a record.

**F4 — LOW — design.** `internal/dobbyengine/tenterbudget.go` (`alertDestination`, `rest := data[cursor.Offset-start:]`): if the events file shrinks between `eventsFileSize`'s `Stat` and `readEventsSpan`'s `ReadAt`, the dobby tick panics.
- `readEventsSpan` returns `data[:read]`, shorter than `size-start`. A destination whose offset lies between `start+len(data)` and `size` then indexes past the end of `data`.
- Fix: clamp the offsets or `size` to `start+len(data)`.

**F5 — LOW — design.** `internal/creelengine/machineinbound.go` (`DeliverMachine`, `readStrands` on `mail.Tented`): a transient strand-listing failure on tented mail reaches the bridge as a daemon refusal. `bridgein.go` `deliver` passes over a refusal, with a notice and the cursor advanced, so the message is lost instead of retried.

**F6 — LOW — design.** `internal/creelengine/tenting.go` (`slackBudget.Refused` is hub-wide) and `internal/slackcli/hook.go` `replyHook`: when the day's first refusal hits another sender, the orch's turn-end hook only ever sees the repeat sentinel and never warns that day.
- Such senders include a tented strand's post to SLACK, the orch's own CLI post, or a cross-machine post.
- D7 asks for the hook to warn once a day on that refusal.

**F7 — NIT — consistency.** `internal/creelengine/receive.go` (the `HubMail.Tented` doc comment, "A hub that does not know the field confirms only mail that does not set it"): it describes the wrong side.
- An old hub ignores the field and confirms regardless.
- What fails closed is the new sending hub answering no to an old receiver's confirm, which omits `tented`.
- Separately, such a sender gets the generic drop notice without the relaunch way forward.

## Tool calls

1. Grep of creelengine for `Inject`/`Forward`/`Interrupt`, the `checkLocalSend`/`refuseTentedReceiver`/`checkMayAct` call sites, `orchroute.Paths` and the refusal `Unwrap` methods. The manifest lacked the other verbs that carry text to a strand, and the error-unwrap chain the hook's `errors.Is` relies on.
2. `forward.go` lines 1-60 and `verbs.go` `inject`/`checkMayAct`. Needed to confirm that neither path checks tenting.

I created no throwaway repositories.
