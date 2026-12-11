---
round: 1
focus:
  - "internal/shuttleengine/relaunch.go relaunchForReprompt: the write now keeps whatever Outcome, Interrupted, NoResume and usage-limit waits the record holds while naming the new strand. Settle what happens when another process stopped or set aside the run before or during this write (new strand live under a terminal record, awaitStartup, who removes the strand), compared with how updateRelaunchRecord in stop.go treats a terminal record."
  - "internal/shuttleengine/stop.go Run.updateState: a failed write now leaves run.state unchanged. For each converted caller (finalize, loadSkillsThenPrompt, typePendingPrompt, setAPIContinued, the notice offsets, markStarted), settle whether any later reader of run.state depended on the field being set in memory after a failed save, and whether the comments there still describe the behaviour."
  - "internal/shuttleengine handle copy versus record: updateState and attach.go reconstruct write the record from disk but leave the handle's other fields as read earlier. Settle whether any reader or writer of run.state (including restoreUsageLimitWait, the !found fallback, and the folding of unrecordedUsageWaits into a record another process made terminal) then acts on or writes back a stale value."
  - "Completeness against the goal: look for any remaining path that writes run.json, or copies a field back into it, from a value read outside the record's lock, including through helpers other than saveRunState, and check the read-then-write of PromptOffset in run.go typePendingPrompt."
  - "internal/shuttleengine/wait.go finalize: it writes Outcome over a record another process may have marked stopped and interrupted. Settle whether the resulting combination of Outcome, Interrupted and NoResume gives resumableAfterInterruption and the other readers the answer the decision record's goal asks for."
  - "internal/shuttleengine/stop_test.go TestRun_RecordWritesKeepFieldsAnotherProcessWrote: settle which converted write sites (relaunch, the two PromptOffset writes) and which updateState branches (absent record, failed write, held unrecorded usage waits) no test exercises, and whether each table row would fail without the fix."
---

Seed focus for round 1, drawn from the committed diff (426182d72..HEAD, one commit) and the decision record's goal. The entries name questions to settle and state no verdict.
