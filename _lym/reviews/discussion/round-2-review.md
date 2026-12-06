---
verdict: BLOCKING
findings:
  - id: F18
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:128
    origin: handler
    summary: "D3 settles a rerouted question whose forward the orch never answers only once the knock-off line reaches the module, but at `halts` no knock-off exists and at `full` with the slack button on the knock-off goes to Slack alone, so the original stays open and the asker's turn end is held with no bound"
    fix: "In D3 (`_lym/discussion/decision-record.md:125-131`), make three changes. First, replace the two sentences that begin `A forward the chases settle unanswered leaves the original open` and `Once the knock-off line for it reaches the module` with this rule: when creel settles the module's forward unanswered, the module settles the original unanswered and mails the orch one information line through D4 naming the question. Creel reports that settle to the module through the `CREEL` sender notice a program that has read receives (`internal/creelengine/doc.go`, Reply discipline). The module's settle ends the asker's hold at every level, as creel's own settle of an orch-held question does today. Second, replace `and no chase line reaches the module` at line 125 with a rule for the dobby's own `[dobby chase]` line about the original, which `readQuestionStalls` now lists through `OpenQuestions` and `chaseStall` sends through the Orch seam D1 hands to the module (`internal/dobbyengine/knockoff.go`): the module takes a chase line for a question it has forwarded or handed to an answerer as no new item, with one log line. Third, in the tier1 `internal/autonomyengine` D3/D4 acceptance bullet (lines 441-443), replace the sentence that begins `A forward the orch never answers` with: at `halts`, a forward the orch never answers is settled unanswered by creel's chases, the module then settles the original unanswered, `OpenQuestions` no longer lists it, and the asker's turn end is released. Also end the preceding line with a full stop in place of its comma. Unverified: whether creel lets a program settle unanswered a message it holds today; if no verb does, name one (new) in D3's creel change beside the mark verb, and in Scope In."
  - id: F19
    severity: LOW
    class: consistency
    location: _lym/discussion/decision-record.md:233
    origin: handler
    carries: F15
    summary: "D6 reads landed from the run's own status through `battenrecipe.LandOutcomeOf`, which the dobby's done-run clear removes within ticks of the landing, so a note whose run was cleared, every note of a task that landed before the change or below `full` included, is never pruned"
    fix: "In D6, replace the two sentences that begin `Landed reads from the run's own status` and `A note whose run's status no longer reads stays` with a source that outlives `dobbyengine`'s done-run clear (`clearDoneRuns` in `internal/dobbyengine/donerun.go`, which runs `battencli.ClearDoneRun` and removes the run directory, `internal/battencli/cleanup.go`). One choice holds on what the code shows: prune a landed task's ruling notes when the dobby counts the run's landing, which `clearDoneRuns` requires before it clears, so the prune runs before the status goes. Then state that a note whose run was cleared before the module saw it stays, or read it from the run's landing record or index row, which `internal/lymdirs` places in the kept directory under the task worktree's `_lym` (`lymdirs.KeptDirName`). Unverified: whether that kept directory still reads from the dobby once the pair is torn down and its task branch archived; I did not read where the records branch keeps it after the clear. Add the cleared-run case to the D6 tier1 acceptance bullet."
prior:
  - id: F1
    status: resolved
    answer: "D3 now counts a program-held question in `isOpenQuestion`, so the asker's hold, the chase on the forward and the knock-off's sight of the original are kept. The settle path the fix added is broken, which F18 raises."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
    answer: "Dropping the `(test)` mark is accepted: the routing is held by the tier1 `internal/orchroute` and `internal/dobbyengine` tests, and the narrowed text is true of the design."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: "Accepted: `notifyHeld` in `internal/shuttleengine/hold.go` sends nothing while a pause covers the run, and `internal/tendercli` posts no hold notice."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: "Accepted: a question's forward carrying no topic keeps creel's supersede from returning it."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: open
    answer: "The fix named the run's own status, not the landing record or index row the finding asked for, and the done-run clear removes that status. F19 carries it."
  - id: F16
    status: resolved
  - id: F17
    status: resolved
---

### [BLOCKING] A rerouted question the orch never answers never settles

**Location:** `_lym/discussion/decision-record.md:128` (D3), with the tier1 `internal/autonomyengine` acceptance bullet at lines 441-443.

**Issue:** D3 settles the original question, which the module holds, only "once the knock-off line for it reaches the module".
That line never reaches the module at `halts`, and at `full` while the orch's slack button is on.
At `halts` the `knock-off` row reads `none` (`internal/stopclass/actions.go`, `ActionKnockOff`), and `chaseStall` posts nothing past the chase (`lymActs(stopclass.ActionKnockOff, level)` in `internal/dobbyengine/knockoff.go`).
At `full` the knock-off goes to the Slack seam, and while the button is on `OrchSentAt` is set without a `sendOrch`, so nothing passes the Orch seam that D1 hands to the module.
Meanwhile creel settles the forward unanswered after its chases.
The orch cannot answer the original, which it does not hold.
The live module marks the original every tick, so the new sweep never moves it.
Under D3's own change to `isOpenQuestion`, `AwaitsReply` then holds the asker's turn end until the asker is removed.
Today creel's settle of an orch-held question releases that hold after its chases.
The record also says "no chase line reaches the module".
But the dobby's question stall now lists the original through `OpenQuestions`, and its `[dobby chase]` line reaches the module through the Orch seam with no stated disposition.
That line can also reach the orch while an answerer still holds the question.
The acceptance bullet pins the settle at `halts` through the path that does not exist there.
All four lenses raised this, and I reached it on my own reading of `knockoff.go`.

### [LOW] D6's landed source is cleared within ticks of the landing

**Location:** `_lym/discussion/decision-record.md:233` (D6); carries F15.

**Issue:** F15 asked D6 to read "landed" from the run's landing record or index row.
The fix reads it from the run's own status through `battenrecipe.LandOutcomeOf` and keeps a note whose status no longer reads.
`clearDoneRuns` (`internal/dobbyengine/donerun.go`) runs `battencli.ClearDoneRun`, which removes a done run's directory once its pair is gone and its landing notice is posted.
So D6 prunes only between the landing and the clear, and never prunes the stale notes the entry saw: those of runs already cleared.
Severity stays at F15's LOW under the carry rule.
Existing-paths, bound-breaker and walkthrough each judged it MEDIUM on its own.

## Rejected

- Existing-paths F-B (the reroute inside `orchroute.Destination` would break `lym loom decision add --by parent`'s admission): D3 already scopes the rule to `Destination` and the other walks "as `internal/orchcli`'s notify paths use them for a run", and its Bound states that decision add still takes only an orch. The lines are also unchanged this round and below BLOCKING.
- Interactions F-C and bound-breaker 5 (a `[dobby chase]` line for a question an answerer or the orch holds): folded into F18, whose fix gives that line its disposition.
- Interactions F-B and walkthrough F-W3 (after the sweep moves an already-forwarded original, a recovered module relays a second answer): this is real, but it sits below BLOCKING, and this incremental round raises new findings only at BLOCKING.
- Existing-paths F-C (once the module stops, the sweep re-delivers notices it already mailed on, since a notice is never settled): real, and below BLOCKING in an incremental round. The duplicates reach the orch, which takes them as at `off`, so nothing is settled without the operator.
- Bound-breaker 3 (the `PostTags.Fallback` fixed at post time can name an orch stopped since, so a moved program-signed notice is journaled undelivered): it needs a beam orch stopped while its dobby is dead. It is below BLOCKING in an incremental round.
- Bound-breaker 4 (beam exclusion against an absent pair's notice): read in context, "a post from a beam or the prime itself" names a beam's or the prime's own post, such as a beam orch's post to the prime orch, not a program notice that carries a run tag. Line 115 is unchanged, and the finding is below BLOCKING.
- Bound-breaker 6 (`Asker` is used by more notices than the Constraints line names): the burler, webster and loom runner notifiers are hold notices, which the line names. The reed OOM notice is the one extra, and D3's "each gains the run's slug when its notice is about a run" covers it. Unchanged line, LOW.
- Bound-breaker 7 (the answerer's guard does not refuse `lym creel post`): a direct post from the answerer reaches the asker as another session's mail, which the parent directive trusts nothing from, so it grants nothing. LOW in an incremental round.
- Walkthrough F-W2, existing-paths F-D and bound-breaker 2 (D6's landed source): kept as F19, carrying F15.
