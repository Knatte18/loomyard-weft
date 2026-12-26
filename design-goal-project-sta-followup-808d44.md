# Turn auto off for a goal beam when its goal is reached

`goal-project-sta-followup-808d44` · Task · enhancement, dobby · draft

Depends on: [`goal-interview`](design-goal-interview.md), [`goal-evaluation`](design-goal-evaluation.md), [`wake-notice-flood`](design-wake-notice-flood.md)

The dobby of a beam under an approved goal turns auto off when a limit of the budget is reached, when the approval is withdrawn and when the project is done.
It does not when the goal is reached, so a beam whose checks are all met keeps auto on until one of those.

The task goal-project-start left this out, because no record said that a goal is reached.
The task goal-evaluation owns the rule that settles it.

The work: have `goalWorkOf` in `internal/dobbyengine/goalautonomy.go` read the recorded reached goal and answer that the work has ended, with that as the reason.
`settleGoalAutonomy` then turns auto off once, as for a reached limit.
Work stopped after two evaluations with no progress should end the same way, since that stop acts as a spent budget does.
The texts that list when auto goes off need the new case: `docs/overview.md`, `contracts/orchrole/role-beams.md`, `contracts/specs/board-policy-goal-spec.md` and the long help of `lym beam start-goal`.

The arbiter of run goal-project-start left this work outside the run when it ruled finding F6 of round 1 at Code-Bouncer: Accept the gap: this task does not turn auto off on a reached goal, since no record says a goal is reached; leave goalWorkOf as it is.
