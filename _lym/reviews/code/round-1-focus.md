---
round: 1
focus:
  - "Run counting: read ClaimRunStart, Store.countGoalRun and every caller that starts, restarts or resumes a task's run (dobby, hand start, run, step, batten and beam paths). Does each start the record and the goal spec call a start get counted and held exactly once? Include the skip on an entry that already carries a run status, a cancelled or failed run started again, and a claim refused partway through a start (what is left behind, and how the caller reports it)."
  - "Budget hold: compare StartRefusal, the start guard's Budget check and the dobby's start rules. Do they agree on which entries are held, including the front-task exemption, entries of other kinds that have runs, nested projects with more than one approved goal above them, and in-flight tasks that must still be able to land? Does goal.md's spec text say what the code does?"
  - "Operator-only protection: can a non-operator session change or escape an approved goal, a check, the budget, the approval, the counted starts or the accepted checks by any write path? Check rename, remove and re-create, kind change, moving a member or a task into or out of the project, done and reopen, merge of two entries or of two machines' boards, replay, and the `evaluation` field on a task, against keepGoalFacts and checkGoalChanges."
  - "Goal parsing: does ParseGoal with bodySection read every body form the goal spec allows, and refuse or read correctly headings or check-like lines inside fenced code blocks, so that an edit cannot change what the approved checks mean while passing the unchanged-goal comparison?"
  - "Telling the limit: does the orch and the operator each hear which limit it was in every case where a start is held? Check the GoalBeam selection in tellReachedBudgets, a project with no beam or no running dobby, the hours limit with nothing waiting to start, note filing retried after a partial failure, and a limit raised then reached again."
  - "Approval as the operator's yes: does every consumer of the feature-note row (triage, draft offers, release, the orch's action table and their docs) pass GoalApproved, and does none open it for an entry outside the project or for a done or withdrawn goal? Check moves of an entry into an approved project by a session that is not the operator's."
  - "Good enough: does AcceptCheck with keepGoalFacts hold the record's rule (should only, orch or operator only, independent agent agreed, recorded for the final report), including what happens to an acceptance when the check or goal changes?"
  - "Scope against the record: how does each run in the project's beam read the goal and checks, and does a project with no goal behave exactly as before this diff?"
  - "Do the tests exercise the changed paths above, and do docs/overview.md, verb help, package docs and the pinned spec agree with the code without restating the spec where it says they must not?"
---

Seed focus for round 1, set from the decision record's Goal section and a skim of the core diff.
The entries are open questions, not findings.
