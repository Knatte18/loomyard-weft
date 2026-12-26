---
round: 2
focus:
  - "internal/boardengine/replay.go (changeEntry, replayFields) with goalapproval.go: after a replay of two machines' writes, can a goal approval or a check acceptance stand over a goal text, check or budget the operator did not see? Try both push orders, and check that a write that changes none of them is not refused."
  - "internal/boardengine/goal.go (bodySection): does the parsed goal hold all the text of its section, including lines starting with # or ## inside a fenced code block?"
  - "internal/boardengine/goalbudget.go (StartRefusal, countGoalRun, ReachedLimits): check which tasks are held and counted when the project is done, when an approved goal is nested under another approved goal, and when a start claimed the last run and then has to be retried. Check that contracts/specs/board-policy-goal-spec.md says what the code does, front tasks included."
  - "internal/triageagent/agent.go (ReleaseWrite) and internal/boardengine judgeTriageRelease: does the agent's prompt agree with what the board guard admits for a feature task under an approved goal, and can the agent run every verb the prompt names?"
  - "internal/dobbyengine/starts.go (startReady, firstPassExited): when one tick spawns more tasks than the budget has runs left, what notices and backoff do the refused ones get, and does a raised limit free them?"
---

The entries point at the edges of the goal approval and budget rules: more than one machine, more than one project level, retries and code fences.
