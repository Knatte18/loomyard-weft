# Warn when a task body names steps a run's session is refused

A task's run cannot clone a hub, write hub-wide config or create tasks on another hub:
`lym fabric clone` is refused outside `.lym/harden-sandbox`, `internal/configcli/hubwide.go` refuses a hub-wide write from a task session,
and `internal/boardengine/taskguard.go` refuses a run session's new task.
In the TypeScript hub trial (`docs/research/typescript-hub-trial.md`) a task asked its writer to clone a sandbox hub, configure it and start a run there,
and the writer could only stop.

The CLI's task writes, the board web page and the filing of a plan's parts now return a `warning` when a task's body names one of those steps.
The warning names the steps found and says to move them into the steps the operator or the hub orch takes before the run starts.
It never refuses the write, and no session gains the power to take the steps.

## What changes

- `internal/boardengine/outsidesteps.go` holds the check.
  `outsideRunStepsWarning` matches each paragraph of the body against pattern groups for three steps: cloning a hub, writing hub-wide config, and creating tasks on another hub.
  A group matches when all its patterns match within one paragraph, so words split across paragraphs stay silent.
  `addedStepsWarnings` compares the entries as loaded with the entries as the write left them.
- `writeReportingSiblings` becomes `writeReporting` and returns a `WriteReport` holding the siblings and the steps warning.
  `UpsertTasksBatch`, `MergeTasks` and `UpsertTaskWithRecord` now return a `WriteReport`; `UpsertResult` and `PromoteResult` gain `StepsWarning`.
- `FileRaddle` now returns the steps warning of the tasks it filed, and its caller in `internal/loomcli/raddlewiring.go` sends each line to the run's parent,
  who releases the filed drafts.
  A failed notice is logged and fails nothing.
- CLI: `upsert`, `upsert --record-file`, `upsert-batch`, `merge` and `promote` put the warning under `"warning"`, joined with any record warning; their help describes it.
- Board web page: a create, edit or promote answers the warning beside the entry, and `board.html` shows it on the entry in the notice style until the entry's next landed write.
- `internal/boardengine/doc.go`, `internal/boardserve/doc.go` and the board skill describe the warning.
  The research note and its index entry record the finding as acted on.

## Design decisions

- A task warns when it is new, its body changed, or it did not warn as loaded.
  So a note promoted to a task, a task an upsert or merge reopens, and a task moved off the `hardener` recipe warn,
  while retitling or relabelling a task that already warned does not repeat it.
- A status change reports no steps warning, so a task `set-status` reopens stays silent.
- A task whose run is a hardener run, by its own recipe or the board's `default_recipe`, is exempt: a hardener run clones hubs inside its own worktree.
- The check reads wording, so a body that only describes such a step also warns.
  The warning text therefore says the body *names* the steps, and tells the writer to move them only if the run is meant to take them.
- "Another hub" matches a qualifier before `hub` (another, other, new, sandbox, trial, second, fresh), `the <name> hub`, and `hub called|named`.
  `the <name> hub` also matches a task on the run's own hub, such as "the same hub"; the warning still holds there, since a run's session is refused creating a task on any hub.
- The third step also matches a form of "start" followed by "run", as in "start one run there", since a run starts only from a task filed on its hub.
- Some writes compute the warning but drop it: `FileFrontTask`, and `Board.UpsertTask`, which keeps only the task.
  So the retro filing (`internal/retrocli`) and the merge-parent task filing (`internal/beamcli/deps.go`) file tasks without a warning reaching their caller.
- Issue intake files notes, and a note never warns; the promote that makes it a task does.

## To check by hand

- Patterns may miss common wordings (`internal/boardengine/outsidesteps.go`, `outsideRunSteps` and `otherHubPattern`).
  Try bodies that name a hub by its short name, as "the hub", or set one up without the word "clone", and check which steps warn.
  The table in `outsidesteps_test.go` covers four such wordings; others are untested.
- The warning may overstate what the body asks (`outsideRunStepsWarning`).
  It now says the body names the steps, but run the patterns over the open entries of a real board
  and check that a body only describing a step reads as a harmless warning, not a false accusation.
- Some write paths may still stay silent (`internal/boardengine/board.go`, `siblings.go`, `recordupsert.go`, `raddlefile.go`, `internal/boardserve/write.go`).
  Confirm each path that files a task or changes its body reports the warning: `upsert --record-file` has no test row of its own,
  and `upsert-batch` and `merge` reach the check only through the shared `writeReporting`.
- On the board web page, save a task whose body reads "Clone a sandbox hub for the trial." and check the warning shows on the entry and clears after the next save that leaves no warning.

## Merge danger

**Door:** two-way
**Blast radius:** board

The board's write results carry the change; the one reach past the board is the new notice `internal/loomcli/raddlewiring.go` sends the run's parent after filing a plan's parts.
