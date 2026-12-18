# Intake caps a flood of untrusted issues

`intake-untrusted-flood` · Task · bug, board · draft

Depends on: [`trial-writer-task-profile`](design-trial-writer-task-profile.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md)

## Seen

Intake keeps an issue from an untrusted account off the board until the operator vets it, so outsiders cannot write notes.
But nothing caps how many such issues intake handles.
Every timed intake (`beam.intake_interval_min`) lists all open issues page by page,
and the intake agent's start names each waiting issue's number.
A flood of thousands of issues on the hub's repository would make every intake slow,
fill the agent's prompt with numbers, and spend GitHub API calls each hour, unattended nights included.

## Idea

- Name waiting issues by count and the first few numbers only, never the whole list.
- Above a threshold of untrusted open issues, skip the agent start and post one line to the orch,
  so a flood costs one notice and no agent run.
