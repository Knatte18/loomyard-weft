---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal adds the warning rule to each path one by one. Instead, one function, addedStepsWarnings, compares the entries as loaded with the entries as the write left them. writeReporting runs it for upsert, batch, merge and promote; UpsertTaskWithRecord runs it through the same Board.report; FileRaddle runs it over the filed entries. Batch, merge and record-file return a WriteReport {Siblings, StepsWarning} rather than each getting a rule of its own. On the two unverified parts: the page shows a write's message per entry in writeControls (board.html), so the warning goes there under a warning style. FileRaddle's caller is the Raddle-File row's File closure in internal/loomcli/raddlewiring.go; the row's result reaches nobody who wrote the bodies, so that closure tells the run's parent, who releases the filed drafts, with orchcli.NotifyParent. Batch and merge reach the check through shared code and get no row. Raddle filing gets a TestFileRaddle row. Record-file gets no row: it calls the same Board.report as writeReporting, and its test board holds only a Sketch note."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed patterns leave one of the summary's own sentences silent: Configure the hub's gate.yaml has no word between the and hub, and no lym config set. The config step therefore also accepts hub's. The proposal's \\S+ became [\\w-]+, so that a span with punctuation, such as run's own, is not read as a hub's name. The set-up form requires hub to end the word, so that a hub-wide key and the hub's README do not match it. Before settling the patterns, I ran them over this hub's 27 open board entries. They match two notes, which never warn, and no task beyond the two the shipped patterns already matched."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The step is renamed to creating tasks on another hub, and starting runs is dropped from the file header and doc.go as proposed. The pattern does not become the bare word task. It is task, or a form of start followed by run, as in start one run. A run starts only from a task filed on its hub, so asking a run to start one there asks it to file a task there. The review's focus note says the trial's own wording (start one run there) warns of all three steps. The bare word run, which caused the false matches F4 names, no longer matches."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Commits:
- `aa6d9c4ba` covers F1, F2, F3, F4, F6 and F7, which share `outsidesteps.go`, `siblings.go`, `board.go` and the test.
- `8b9af1044` covers F5.
- `7a0812314` covers the self-check fixes.
- I also edited `_lym/landing/summary.md` (left uncommitted under `_lym`), and `lym loom validate-description` passes.

- **F1, fixed differently.**
  - `addedStepsWarnings` in `internal/boardengine/outsidesteps.go` builds the steps warning of one write, one line per task.
    `Board.report` and `writeReporting` (renamed from `writeReportingSiblings`) in `siblings.go` return it in a new `WriteReport`, beside the siblings.
  - `UpsertTasksBatch` now returns `(WriteReport, error)`.
    `MergeTasks` and `UpsertTaskWithRecord` now return `(Task, WriteReport, error)`, and `FileRaddle` returns `(string, error)`.
  - CLI: `upsert-batch`, `merge` and `upsert --record-file` put the warning in `"warning"`.
    `outputSuccessWithCount` and `outputSuccessWithTask` take a warning.
    The help of `upsert-batch` and `merge` describes it.
  - Web page: `applyWrite` and `promote` (`internal/boardserve/write.go`) return the joined warnings, and `serveWrite` answers them under `"warning"`.
    `board.html` shows them on the entry.
  - Raddle: the `File` closure in `internal/loomcli/raddlewiring.go` sends the parent each warning line.
  - `doc.go`'s Steps outside a run section and the summary's write paths now match.
- **F2, fixed differently.**
  - `otherHubPattern` also matches `the <name> hub` and `hub called|named`.
  - Each step now holds pattern groups.
  - Clone gains `lym fabric clone` and set up, create or make a hub.
  - Config gains `hub's` and `lym config set` with `hub`.
  - New rows cover the four wordings.
- **F3, fixed.**
  - The warning now reads: the body of task %q names …, which a run's session is refused; if its run is meant to take those steps, move them into the steps the operator or the hub orch takes before the run starts.
  - The same wording is in the doc comments, both help texts and the test's literal.
- **F4, fixed differently.**
  - The step is renamed `creating tasks on another hub`, and starting runs is dropped from the header, the doc comment and `doc.go`.
  - The pattern is `task`, or start followed by run, as the frontmatter explains.
- **F5, fixed.** `plugins/ly/skills/board/SKILL.md` describes the warning, with the step names F4 left.
- **F6, fixed.**
  - A task warns when it is new, its body changed, or it did not warn as loaded.
  - The `RecipeMovedOffHardenerWarns` row covers it.
- **F7, fixed.**
  - `outsideRunStepsWarning(task, recipe)` now takes the recipe, and every caller passes `b.RecipeOf`.
  - The `TaskRunningTheHardenerDefaultIsSilent` row runs on a board with `DefaultRecipe: "hardener"`.

Red check (`lym gate test ./internal/boardengine -- -run 'TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun|TestFileRaddle$'`).
I made three breaks at once:
- `addedStepsWarnings` read `task.Recipe` and dropped its prior-warned check;
- `otherHubPattern` lost `the <name> hub`;
- `FileRaddle` dropped its warning.

These failed:
- `TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun/TaskRunningTheHardenerDefaultIsSilent`;
- `TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun/RecipeMovedOffHardenerWarns`;
- `TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun/NotePromotedToATaskWarns`;
- `TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun/TaskOnAHubNamedByItsNameWarns`;
- `TestFileRaddle/APartWhoseBodyNamesARefusedStepWarns`.

The run reported 7 failed in all, counting the two parent tests.
After the restore, `git diff` was empty.
The rows that assert F3's wording compare against a literal string, so any change to the text fails them.

Gate: `lym gate test ./internal/boardengine ./internal/boardserve ./internal/boardcli ./internal/loomcli` passed after the last change, with 3254 passed, 0 failed and 59 skipped.

## Self-check

- fix-code-correctness, LOW, raddle steps warning lost when the store write fails after the save: fixed.
  `FileRaddle` builds the warning from the filed entries through `filedStepsWarning`, in the retry branch too.
- fix-proposal, LOW, the same raddle retry loss: merged with the item above, fixed.
- fix-code-consistency, MEDIUM, docs say a reopened task warns but `set-status` reports nothing: fixed.
  `doc.go`, the `addedStepsWarnings` comment, `SKILL.md` and the summary now say a status change reports no warning, and that an upsert or merge that reopens a task does.
- fix-code-consistency, LOW, `internal/boardserve/doc.go` does not name the `"warning"` answer: fixed.
- fix-code-consistency, LOW, the page shows the warning in the error style: fixed.
  A `state.warnings` map now renders with the `notice` class.
- fix-code-consistency, LOW, the summary says `WriteReport` is beside the siblings: fixed.
- fix-proposal, LOW, the set-up pattern matches `a hub-wide key` and `the hub's README`: fixed.
  `hub` must now end the word.
- fix-proposal, LOW, `the <name> hub` matches `the same hub` while the step says another hub: disputed, premise false.
  A run's session is refused creating a task on any hub (`internal/boardengine/taskguard.go`, `checkTaskCreation`, as the review's focus notes say), so the warning's claim holds for a body naming a task on its own hub.
- fix-proposal, LOW, `SKILL.md` misses F6's triggers: fixed.
  The skill lists them, and says a reopen through `set-status` adds no warning.

## Disputed

None of the review's findings.
The one disputed self-check finding is listed under Self-check.

## Deferred

None.

## Rulings

None reached this round.
