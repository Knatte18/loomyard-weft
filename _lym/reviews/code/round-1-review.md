---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/verbs.go#inject
    summary: Inject and forward carry text from a tented sender to an untented strand without the tented-to-untented check, so a tented orch or program still instructs an unconfined session through creel.
    fix: "In internal/creelengine/verbs.go, in `(s *Store) inject`, right after the `s.checkMayAct(sender, target.Name, \"inject into\")` check, add `if sender.Name != target.Name { if err := s.refuseTentedReceiver(sender, target.Name); err != nil { return InjectResult{}, nil, err } }`. The `sender.Name != target.Name` guard keeps a strand's remote-control command inject into its own session working. In internal/creelengine/forward.go, in `(s *Store) Forward`, before `strands, err := s.readStrands()`, add `if err := s.refuseTentedReceiver(sender, receiver); err != nil { return err }`. This refuses a tented holder's forward to an untented strand, whoever wrote the message. In internal/creelengine/tenting_test.go, add two rows to `TestStore_TentedSenderMail` driving `e.store.Inject(tented(orchSender), beta, \"push the tree\", 0, false)` and a `Forward` of mail the tented sender holds to `beta`. Each wants the refusal naming the relaunch of beta, and nothing journaled to beta. The test needs a `kind` field beside `reply` to choose the verb. Unverified: which helper in the test env builds an orch sender; `strand(orch)` is assumed."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/tenting.go#checkLocalSend
    summary: The tented Slack budget is spent before the post or reply is stored, so a refused or failed post keeps its bytes spent. A reply to SLACK mail the sender does not hold can burn the day's budget.
    fix: "Make a refused or failed post spend nothing. (1) Add `refundSlackBudget(sender Sender, body string)` beside `spendSlackBudget` in internal/creelengine/tenting.go. It does nothing for an untented sender or a nil seam, and otherwise subtracts `len(body)` from the record's Bytes under the same `state.UpdateJSON` when the record's Day is today, never below 0. A refund that fails is logged at Warn. (2) In `(s *Store) post` (verbs.go), when `interruptBeforePost` refuses with nothing interrupted, or `storePost` returns an error, call `s.refundSlackBudget(sender, body)` if the receiver is this hub's relay program. Compute that once, as `checkLocalSend` does with `agentname.FormatProgram(s.geom.Shortname, BridgeProgram)`. (3) In `relayReplyCheck` (verbs.go), while it holds `s.mu` and reads `original`, answer the not-in-pool and not-the-holder refusals that `ReplyWith` would give, worded the same, before `checkLocalSend` runs. In `ReplyWith`, call `refundSlackBudget` when the locked step returns an error and `repliedTo` is the relay program. (4) In `postMachine` and `replyAcrossMachinesLocked` (crossmachine.go), call `refundSlackBudget(sender, body/text)` when the journal append fails. Add a row to `TestStore_TentedSlackBudget` that replies, as a tented sender who does not hold it, to SLACK mail with a body past the limit. Then a post within the limit must still pass."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#recordRevivalTented
    summary: An untented revival, the switch-off case in every hub included, now fails whenever the strand has no run record and any sibling run directory lacks a readable run.json, because findRunByStrand then answers an error that does not wrap ErrNoRunRecord.
    fix: "In internal/shuttleengine/tenter.go `recordRevivalTented`, treat every `findRunByStrand` error as finding no record: log it at Warn (\"shuttle: the run record of the revived strand could not be found to mark its tenting\", with the strand and the error) and return nil. Keep the abort in `reviveRecordingTented` only for a failed `updateRunState` write of a record that was found. This is safe for D8: when the strand's own run.json is the unreadable one, creel's `StrandTented` gets the same `FindRun` error and `judgeReceiver` counts the receiver untented, so no tented mail reaches it. Add a `TestRevivalLine` row with the switch off, no record for strand-1 and a sibling directory under runRoot whose run.json does not decode. It wants the unwrapped line and no error. Update the reviveRecordingTented doc comment and the shuttleengine doc.go line \"A record that cannot be found or written fails the revival\" to say that only a failed write does."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/tenterbudget.go#alertDestination
    summary: When the events file shrinks between eventsFileSize and readEventsSpan, a destination whose offset lies past start+len(data) slices data out of range and the dobby tick panics.
    fix: "In internal/dobbyengine/tenterbudget.go `alertDestination`, before `rest := data[cursor.Offset-start:]`, add `if cursor.Offset-start > int64(len(data)) { return nil }`. The cursor stays, and the next read sees the shorter file and rereads it from its start."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/creelcli/tenting_test.go#TestHubTentingReadsAnOrchWithNoStateAsUntented
    summary: The acceptance rows on revived receivers are held only at the record shuttle writes. No test reads a tented launch record back through creelcli's seam, which creel uses to judge a receiver.
    fix: "In internal/creelcli/tenting_test.go, extend the test into a table and rename it to `TestHubTenting_ReadsTheOrchsLaunchRecord`. Keep the no-state rows. Add rows that write the prime orch's state at `orchroute.Paths(location).StatePath`, where location is the `lymcwd.NamedWorktree(hubPath, \"repo\")` the existing test already resolves, with `run_dir` naming a temp directory whose run.json holds `{\"tented\":true}` (want true) or `{}` (want false). Unverified: the JSON key name of `orchengine.State.RunDir`; read it from internal/orchengine/state.go before writing the fixture."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:430
    summary: The internal/creelconfig/ module row still says creel.yaml holds only the trusted hubs' shortnames, and leaves out the new tented Slack byte budget.
    fix: "In docs/overview.md line 430, change the row's text to: the hub-wide `creel.yaml` config: the shortnames of the hubs whose orch this hub obeys, and the daily Slack byte budget of the hub's tented senders"
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1153
    summary: The Slack passage on the turn-end hook does not say that a reply refused on the tented senders' daily Slack budget is dropped, with one warning a day.
    fix: "In docs/overview.md after line 1154 (the `halts` or `full` line), add: `  A reply creel refuses because the day's Slack budget of the hub's tented senders is spent is dropped, and the hook logs a warning on the day's first such refusal.`"
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:61
    summary: The blast radius names creel, but the diff can also break the revival of every strand (RevivalWrap now fails a revival), the prime dobby's tick and the cross-machine Slack envelope.
    fix: "In _lym/landing/summary.md, change the `**Blast radius:**` line to `**Blast radius:** hub`."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/creelengine/receive.go#HubMail
    summary: The HubMail.Tented doc comment describes the wrong side of a mixed-version exchange. An older hub ignores the field; what fails closed is a newer sending hub answering no to an older receiver's confirm, which omits it.
    fix: "In internal/creelengine/receive.go, replace the line `// A hub that does not know the field confirms only mail that does not set it.` with `// A receiving hub that does not know the field confirms without it, so the sending hub answers no for tented mail and it is dropped.`"
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/tenter_test.go:429
    summary: The failure messages of TestRevivalLine still name revivalLine, which the diff renamed to reviveLine and wrapped in reviveRecordingTented.
    fix: "In internal/shuttleengine/tenter_test.go lines 429, 434, 437, 440 and 444, replace `revivalLine(%q)` with `reviveRecordingTented(%q)`."
---

### [BLOCKING] Inject and forward bypass the tented-to-untented rule

**Location:** `internal/creelengine/verbs.go#inject`, `internal/creelengine/forward.go#Forward`

**Issue:** `refuseTentedReceiver` runs only through `checkLocalSend`, which `post` and `relayReplyCheck` call.
`inject` checks only `checkMayAct`, which lets every privileged sender (an orch or a program) through, so a tented orch types text straight into an untented strand's pane.
`Forward` checks only `checkReceiverLocked`.
D8 says creel carries no mail from a tented strand to an untented one, that a tented orch "cannot reply to that worktree's agents", and that "creel is the one channel this closes".
Inject is a creel message kind that reaches the agent more directly than a post, so the channel stays open.
The loom decision notice D8 names, sent as `<shortname>:LOOM` from a tented pane, has the same path through inject.

### [MEDIUM] The Slack budget is spent before the post is stored

**Location:** `internal/creelengine/tenting.go#checkLocalSend`; `internal/creelengine/crossmachine.go#postMachine`; `internal/creelengine/crossmachine.go#replyAcrossMachinesLocked`; `internal/creelengine/verbs.go#ReplyWith`

**Issue:** `spendSlackBudget` commits the bytes to the budget record before the post is journaled.
Later refusals leave them spent: the interrupt check, `storePost`, and above all `ReplyWith`'s locked holder and pool checks, which run after `relayReplyCheck` has spent.
The same holds for a journal append that fails in either cross-machine path.
D7 counts "each post a tented strand sends", and the refusal text says "nothing was posted", yet the budget counts posts that never went out.
A tented strand can exhaust the hub's day with replies that are refused.

### [MEDIUM] A revival fails on any unreadable sibling run directory

**Location:** `internal/shuttleengine/tenter.go#recordRevivalTented`

**Issue:** `findRunByStrand` answers a plain error, not `ErrNoRunRecord`, once any directory under the run root lacks a readable `run.json`.
This happens with a run mid-start or a damaged record (`internal/shuttleengine/rundir.go` `findRunByStrand`).
`recordRevivalTented` passes that error up, and `reviveRecordingTented` then aborts every untented revival, including in hubs with `shuttle.tenting` off, where a revival never failed before.
The abort guards nothing in that case: creel's receiver check reads the same `FindRun` error and already counts the strand untented.

### [LOW] The dobby panics when the events file shrinks mid-read

**Location:** `internal/dobbyengine/tenterbudget.go#alertDestination`

**Issue:** `readEventsSpan` returns `data[:read]`, which can be shorter than `size-start` when the file shrinks between the `Stat` and the `ReadAt`.
A destination whose offset lies past `start+len(data)` then slices out of range.

### [LOW] No test reads a revived receiver's record through creel's seam

**Location:** `internal/creelcli/tenting_test.go#TestHubTentingReadsAnOrchWithNoStateAsUntented`

**Issue:** The acceptance criteria ask a tier0 test to hold "a revived receiver whose revival ran under tenter is tented; a receiver revived without tenter after a tented launch is untented".
The diff holds the record write in `TestRevivalLine`.
Only the no-state orch case pins the seam creel judges receivers through.
A seam that read the wrong field or the wrong run directory would pass every test.

### [LOW] The overview's creelconfig row omits the new key

**Location:** `docs/overview.md:430`

**Issue:** The row still describes creel.yaml as holding only the trusted hubs' shortnames.

### [LOW] The overview's Slack hook passage omits the budget drop

**Location:** `docs/overview.md:1153`

**Issue:** The passage spells out what the turn-end hook posts and skips, but not that a reply refused on the tented senders' budget is dropped with one warning a day.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:61`

**Issue:** Beyond creel, the diff changes when a strand's revival fails, adds a step to the prime dobby's tick, and changes the cross-machine envelope that peers parse.

### [NIT] The HubMail.Tented comment describes the wrong side

**Location:** `internal/creelengine/receive.go#HubMail`

**Issue:** An older hub ignores the field rather than confirming selectively.
The mixed-version case fails closed because the newer sending hub compares `Tented` in `Confirm`.

### [NIT] Test messages still name revivalLine

**Location:** `internal/shuttleengine/tenter_test.go:429`

**Issue:** The function was renamed, but five failure messages keep the old name.

## Rejected

- code-correctness F5 (a strand-listing failure on tented machine mail is lost as a refusal): every error the daemon answers reaches the bridge as a refusal, a journal append failure included, so this is the existing contract of `DeliverMachine`. For tented mail, losing the message fails closed.
- code-correctness F6 (the hub-wide refused flag can keep the orch's hook from warning): the day's first refusal reaches its own sender with the full refusal text. D7's "warns once a day" is met as at most once, and keeping the flag outside the tent is the reason the summary gives.
- code-scope NIT (cutHost also strips control characters): D6 cuts the host because a tented program chose the text. Stripping control characters serves the same stated purpose, and the summary declares it.

## Focus notes

- DeliverMachine's drop: a re-read does not loop. `bridgein.deliver` treats the daemon's answer as a refusal, posts one notice per episode and passes the cursor on, so the drop is journaled again only if that cursor is lost.
- Mixed versions: an older receiving hub's confirm omits `tented`, the newer sender's `Confirm` answers no, and the mail is dropped; an older sender's mail reaches a newer receiver as untented. Both match D8. Only the comment is wrong (F9).
- D7's counted receivers, `<shortname>:SLACK` through `checkLocalSend` (posts and replies) and `<machine>::<name>` through `postMachine` and `replyAcrossMachinesLocked`, match the call sites. Only the timing is wrong (F2).
- `senderTented` and `judgeReceiver` give D8's answer in each listed case, and tier0 rows named `GuardsTheGoal_` exist for the program and EXTERNAL rows.
- The budget file sits under the per-user state directory, named through `lymdirs` and unique per hub through the hub-path hash in `SocketDirName`.
- The revival's abort on untented is not a PATTERN departure. Its trigger set is too wide (F3).
- The dobby reader meets D6's clauses and its acceptance rows. `cutHost` drops a split rune through `strings.ToValidUTF8`. The only defect is F4.
- The changes to slackengine and lymdirs are forced by D8's envelope and D7's state file. An envelope without `tented=1` still parses.
- Both declared PATTERN entries land with their declared text, and every test the two background files name exists.
