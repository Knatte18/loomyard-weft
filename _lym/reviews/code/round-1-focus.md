---
round: 1
focus:
  - "internal/shuttleengine/run_test.go, gatedRunWithNotice and paneReed.onFirstKey: trace the production paths of Run.Send and the gated re-prompt (send.go, run.go, gatehold.go) and settle whether the first SendKey always falls inside the re-prompt's hold of the send lock and after the first gate evaluation has released the gate hold, and whether any schedule of the notice goroutine can still meet a gate hold or type out of the asserted order."
  - "internal/shuttleengine/run_test.go, the onceStepClock step and afterNotice: settle whether the wait for the notice can deadlock or fire too early on any path of Wait, including whether the notice Send depends on progress from the goroutine that is blocked, and whether noticeStarted, noticeSent and noticeErr are accessed without a race when the notice never starts, starts late or fails."
  - "TestRun_Send_ConcurrentSendsTypeInSequence, subtest 'a send beside a gated re-prompt' and its doc comment: settle whether the test still checks the per-run send lock it names, that is whether it would fail if the lock were broken, and whether the claims that the notice waits out the re-prompt and costs the gate no attempt are held by the code and assertions. Check too that the other callers of paneReed and gatedRunWithNotice keep their behaviour."
  - "Commit messages, _lym/landing/summary.md and the decision record's added entry: check each claim against the code (the quoted refusal, the seat engine's retry of ErrSessionBusy, the hang-free failure when the notice never starts, the Merge danger lines), and settle what the rubric's Root-Cause rule requires of this range given the 'No bug fixed' entry."
---

Seed pass: no round has been judged yet.
The code change in the range is confined to one test file, so the open questions are the new synchronization's soundness and what the changed subtest still proves.
