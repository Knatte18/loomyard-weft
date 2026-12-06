---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Card 3 moves Store.Forward to forward.go and LogFilter, Store.Log, LogEntry and LogEntry.TypesInject to log.go, puts SettleUnanswered in chase.go, lowers verbs.go's ratchet entry and removes fold.go's. Read in code: Forward and the log view are about 70 lines of verbs.go (1599), LogEntry with TypesInject about 55 lines of fold.go (1004), so fold.go lands near 950 plus card 3's and card 4's few added lines, under the cap, and the guard refuses a ratchet entry for a file at or under it. Card 4 keeps its code in fallback.go, and card 6 and card 10 name their destination files."
  - id: F2
    status: resolved
    answer: "Cards 7 and 10 now name the kind notice with its own stencil, and no plan card names a landing kind. Every Deps.Notice caller read (land.go, orphan.go, pushsummary.go, knockoff.go, owned.go, passes.go, describe.go, starts.go, tidy.go, parked.go, loop.go) sends a line no row covers, which the notice kind sends as information."
  - id: F3
    status: resolved
    answer: "Card 5 answers the orch unchanged with one Debug line when PrimeName, ReadOriginFor, ParentOf or DobbyGeometry fails, and RunPostReceiver returns no error. DobbyGeometry (hubgeom/dobbygeom.go:32-36) fails for a parent beam with no directory, and the new TestRunPostReceiver row for pair n reaches exactly that failure. AutonomyQuietly (hubgeom/autonomy.go:49) answers read false on a failed read, which stopclass.Decide reads through the row's unread column as card 5 says."
  - id: F4
    status: open
    answer: "The fix added the unanswered check before Reply, but its drop conditions still miss one refusal creel makes and name two events that never occur on a message. Carried as F12."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
findings:
  - id: F12
    severity: LOW
    class: consistency
    carries: F4
    location: _lym/plan/09-autonomy-module.md#Intent
    summary: "Card 9's relay drops a reply when the log shows an unanswered, expired or aged event on the original, but expired and aged are inject events that never carry a question's id, and creel's other refusals for an original it no longer holds are plain error strings the relay cannot tell apart from a transient failure, so a reply to an original that left the pool is retried forever."
    fix: "Card 9 Intent, the relay paragraph: replace the drop condition 'the log shows an unanswered, expired or aged event on the original' with 'the log filtered by the original's id shows an unanswered event or a fell-back event, or shows no event at all, which is an original that left the pool'. Drop the sentence that names creel's refusal that the original is not the module's to reply to as a thing the relay matches, and say that the relay reads the fell-back event card 4 journals instead, since ReplyWith's refusals (verbs.go:337 and :343) are fmt.Errorf strings with no sentinel to match. Then 'any other failure ends the read handler with its error' holds only for a transient failure. Unverified: the id field of the fell-back record, which card 4 leaves to the implementer, so card 4's Intent must say that eventFellBack carries the message's id in ID, as eventUnanswered does at chase.go:253, for Log's id filter to match it."
---

### [LOW] Relay drop conditions name events a message never gets and miss the pool-gone refusal

**Location:** `_lym/plan/09-autonomy-module.md#Intent`

**Issue:** Card 9 has `relay` read `Log` filtered by the original's id and drop the reply on an `unanswered`, `expired` or `aged` event.
`Store.Log` matches `entry.ID == filter.ID` (verbs.go:1164), and `expired` and `aged` are inject events: `fold.go:504-508` applies them to `p.injects`, and `deliver.go:693` and `verbs.go:1514` write them with an inject entry's id.
A question's id never carries them, so those two conditions never fire.
Only `unanswered` (chase.go:253) settles a question without a reply.
`Store.ReplyWith` (verbs.go:332-356) also refuses an original that is no longer in the pool, and when the dobby was down past retention the module's entry outlives the message.
The refusal is a plain `fmt.Errorf`, so card 9's rule that any other failure ends the read handler keeps the reply unread.
The next tick then fails the same way, the read never acknowledges, and the module stops writing its tick record until its mailbox is cleared by hand.
The fallback keeps that safe, since the orch takes the posts as at `off`, but the module is stuck.
The not-the-holder refusal that card 4's move causes has the same shape: card 9 says it is dropped, but names no way to tell it from another failure.
No new test is needed.
`TestModule_RelaysAQuestionThroughTheOrch` can gain one assertion on its existing run, which is optional.
