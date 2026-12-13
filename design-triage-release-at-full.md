# Release triaged tasks in the triage step where the orch holds the release

`triage-release-at-full` · Task · enhancement, dobby, orch · starting · Worktree-Create

Depends on: [`triage-quiet-period`](design-triage-quiet-period.md)

## Seen

At autonomy `full` a triage line asks the orch to bundle notes into draft tasks and release none,
since each comes back as the autonomy module's draft offer (`internal/dobbyengine/triage.go`).
The offer goes out only once no waiting offer has changed for `offerQuietWindow` (10 minutes), capped at three windows
(`internal/autonomyengine/release.go`).
At `full` the `release-draft` row gives the release to the orch anyway, so the second step only delays it:
on 2026-12-13 four triaged drafts sat unreleased until the operator asked why.

## Idea

Where the `release-draft` row gives the orch the release at the worktree's level,
the triage line asks the orch to release each task it makes in the same step,
after setting the waits the draft offer would name: each open task that shares a module label with it and runs or stands released,
and each other draft from the same line that shares one.
The line names those waits, as the draft offer does today, so the orch need not work them out.
The draft offer still covers drafts made outside triage, and every level where the row reads `operator`.
