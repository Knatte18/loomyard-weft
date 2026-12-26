---
round: 1
focus:
  - "Sleep recording order: in the dobby daemon, is the sleep that just ended already in State.Sleeps when summarisePushes reads it on the first tick after a wake? Check tick order, which `record` value is passed, and what trims Sleeps."
  - "Push threshold semantics: the record's Idea says to count the threshold in awake time, while pushsummary.go compares wall time and also requires no sleep end within the threshold. Where do the two differ (e.g. repeated short sleeps, a push long owed before a short sleep), does the result meet the Goal, and is a departure recorded?"
  - "gateUntilJudged in landingshed/finalize_outage.go: the notice now waits for the first pause even with no wake. Trace every exit (gate passes, a run joins, pauseBeforeGate or recheckLock returns an ending, the row restarts) and settle which lose a notice the orch needs. Check the Goal's 'check first how the post is timed' against the Root-Cause, and whether a sleep is on record by the time WokeRecently is read."
  - "wokeRecently in loomcli/landingnotice.go: does the prime's dobby state record hold the sleeps of this machine at the time of the read, including when that dobby is not running or has not ticked since the wake? Is reusing the push notice threshold as the grace what the record asks?"
  - "The relay's two-mails case: besides handOnQuestion, find every path by which a question and the same agent's held-turn notice can both reach the orch (question sent to the orch with no answerer, a refused reply, a notice processed before or after the question, a retried hand-on). Also: with Held gone from answererEntry, is any case left where the orch needed that notice and no question follows (answerer died or ended with no hand-on)?"
  - "Docs against code: overview.md, relayengine/doc.go, dobbyengine/doc.go, landingshed doc.go and deps.go, and the template.yaml key comment. Check each states what the code now does, and that commit d857ad1de's removal of the line 'The step lands nothing by itself' from dobbyengine/doc.go drops no statement needed there."
  - "Tests: do the changed cases in finalize_batch_test.go, pushsummary_test.go, answerer_test.go and readsfamily_landing_test.go still check what their names and comments say, including the all-clear path and the notice count per case?"
---

Seed pass: the entries name open questions, drawn from the decision record's Goal and the committed diff.
The record's Decisions and Constraints sections are empty, so its Goal is the answer key.
