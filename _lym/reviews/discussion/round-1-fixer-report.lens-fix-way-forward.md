```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: checking that each way forward the fix introduced can be carried out and makes progress.

**1. MEDIUM. A rerouted question whose forward goes unanswered never settles, so the asker stays held.**
- **Changed text:** D3, "The original settles only when the module relays a reply to it or its asker is removed. A forward the chases settle unanswered leaves the original open, so the knock-off takes it as any question left past its chase."
- **Evidence:**
  - Today the chases settle a question a strand holds as `no-reply` (`internal/creelengine/chase.go`, `UnansweredNoReply`), and that ends the asker's hold.
  - After the fix, `isChaseable` never runs on the original. Its only exits are a reply the module relays or the asker's removal.
  - The knock-off line goes to the orch through the module. An answer to that line, from the orch or the operator, is not a reply to the original, and no stated step settles the original.
  - The asker's turn end then stays held through `AwaitsReply` until the run deadline. `internal/shuttleengine/replyhold.go:45` says the hold "never extends the run deadline", so the deadline is the only bound.
  - The fix needs a step that settles or answers the original once the knock-off is settled. One option: the module settles it unanswered when its forward settles unanswered, after the knock-off has read it.

**2. MEDIUM. A stuck module or dead dobby still strands any item it has already taken.**
- **Changed text:** D3 Bound, "The module marks each item taken in creel once it has acted on it, forwarded it or handed it to an answerer. Creel's sweep (new) moves an untaken post held past `StaleAfter` … This covers a live but stuck module and a dead dobby alike."
- **Evidence:**
  - The sweep moves untaken posts only. Two cases fall outside it:
    - A question handed to an answerer whose module then hangs or dies. No hand-on at the deadline happens (D11).
    - A forward whose orch reply lands in the program's mailbox after the module stops. No relay happens (D4).
  - In both cases the original stays open, per D3's new rule.
  - The knock-off is no way out:
    - It runs in the dobby, so a dead dobby runs none.
    - For a stuck module, the knock-off's chase line is handed to that same module in process (D1: "Each Post seam the dobby has to the orch hands its line to the module"), not posted through creel, so the sweep never sees it.
  - So the claim "covers a live but stuck module and a dead dobby alike" holds only for untaken posts.
  - One fix: let the sweep also move a taken original whose tick record has gone stale and that has no relayed reply, or narrow the claim and name the gap.

**3. LOW. The new acceptance clause names a test that cannot drive the knock-off.**
- **Changed text:** tier1 `internal/autonomyengine` bullet, "an orch that never answers the forward leads to the knock-off."
- **Evidence:** the knock-off lives in `internal/dobbyengine` (`readQuestionStalls`, `knockoff.go`). The record says dobbyengine executors are reached through seams that the beam wiring fills. A module-package test can assert only that the original stays listed by `OpenQuestions` after the forward settles unanswered. The clause should name that assertion, or put the knock-off half in the `internal/dobbyengine` tier1 test.

**4. LOW. D6 hands an unreadable-status note to a step that may not take it.**
- **Changed text:** D6, "A note whose run's status no longer reads stays, for the tidy agent (D7)."
- **Evidence:**
  - D7 lets the tidy agent remove only "a note whose work a landed task's commit already did". A `Decision for <slug>:` ruling note records a call, not work, so D7's criterion does not plainly reach it.
  - Unverified: whether a run's status still reads after its teardown. If it does not, D6 prunes only in the window between landing and teardown, and most ruling notes fall to this unclear hand-off.

**5. LOW. D8 routes releases by origin, but the module cannot tell the two origins apart.**
- **Changed text:** D8, "The release asks `darn-from-triage` for a draft triage made from triaged notes, and `release-draft` for any other draft."
- **Evidence:** D8 says the triage agent makes the drafts from both triaged notes and the sweep's notes. Nothing stated marks a draft's origin, so the module has nothing to read when choosing between the two rows. Both read `lym` at `full`, so the outcome is the same, but the routing as written cannot be carried out.

I created no throwaway repositories.

Tool calls:
- One grep of `internal/shuttleengine/replyhold.go`, to learn whether the asker's reply hold has its own limit. My context had only the file's name.
