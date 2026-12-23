---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/fixerformat.go:59
    summary: "A formatting commit that fails leaves the rewritten files staged and dirty, so the fixer guard fails a passing call and blames the fixer"
    fix: "In formatFixerEdits, act on the `unlanded` result of sourceformat.CommitRewrite, which it now drops: when it is true, write each file of `committed` back to its bytes from before the formatting and unstage it. The bytes are in Outcome.originals, which is unexported, and Step.putBack in internal/sourceformat/step.go is an unexported method over all of outcome.Rewritten. So export from internal/sourceformat a function that puts a given list of an Outcome's files back under a root and unstages them with repo.UnstagePaths, have Step.putBack call it with outcome.Rewritten, and call it from formatFixerEdits with `committed` alone, never with the uncommitted files. Keep the existing warning for the error, and log one for `unlanded` with a nil error too."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/fixerformat.go:53
    summary: "A source file a formatter program changes without being asked is neither committed nor put back, though the format step handles that case"
    fix: "In formatFixerEdits, after sourceformat.Format and before CommitRewrite, put back every dirty source file that is neither in outcome.Rewritten nor in `uncommitted`, also when outcome.Rewritten is empty. Step.putBackUnasked in internal/sourceformat/step.go does this for a clean worktree but is unexported: export it, or a function it calls, taking the list of files to leave, and pass outcome.Rewritten together with `uncommitted`, so no uncommitted card work is written back to HEAD. Log the notes it returns, and log an error as a warning. Unverified: that rustfmt rewrites the module files of a file it is given was not run here; the format step's own handling of unasked changes is the evidence that the case is expected."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfixer.go:276
    summary: "The fixer guards judge the tree after the formatting, so card work whose only uncommitted change is formatting is reported as committed or reverted by the fixer"
    fix: "Let cardFixerKit.settledTree in internal/gatecli/fixerformat.go return two identities: the tree as the fixer left it, read before the formatting, and the settled tree, read after it. In fixAndRerun and settleLiveFixer pass the first to appendFixerTreeFindings, since those guards judge the fixer's own edits, and keep the settled one for rewriteTreeIdentity. Update settledTree's docstring."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfixer.go:202
    summary: "settleLiveFixer can add a formatting commit but leaves the current run's tree.json at the old tree, so a repeated call reads the tree as changed and runs the gate again"
    fix: "In settleLiveFixer, keep the settled identity kit.settledTree returns, and when no fixer finding ends the call, write it with d.rewriteTreeIdentity before the phase goes back to phaseStarting, as fixAndRerun does before its re-run."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfixer.go:46
    summary: "The reply's mark says the run above decides the result, which is false when a fixer guard fails the call after a passing re-run"
    fix: "Reword earlierReplyLine to state only the reply's age, for example: \"The cold fixer wrote this reply before the run reported above: it describes the earlier, failed run and the tree of that time, not the run above.\" Keep the words \"earlier, failed run\", which TestRunWithFixer asserts. In _lym/landing/summary.md, change the matching claim \"that the run reported above decides the result\" the same way."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/languages.md:89
    summary: "The documents that define gate.format still describe only the row-end step, and languages.md says a failed gate leaves the files as the agent wrote them"
    fix: "In docs/languages.md, under `formatter`, add that the files a card gate's cold fixer leaves are formatted before the gate runs again, uncommitted ones in place, and limit the sentence \"A failed gate leaves the files as the agent wrote them\" to a failure with no such fixer. Say there that `gate.format: false` turns both off. In internal/gateslot/doc.go, extend the `gate.format` lines (\"false turns a run's format step off\") with the fixer's files. In docs/overview.md, extend the `internal/sourceformat/` line's \"`gate.format: false` turns the step off\" the same way."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/detachfixer.go:170
    summary: "settleLiveFixer now formats files and may commit, but its docstring and the package doc describe the formatting only for the red-verdict path"
    fix: "Add a sentence to settleLiveFixer's docstring saying that the files the fixer left are formatted before the gate runs while the kit formats. Add one to the `# Card fixer` section of internal/gatecli/doc.go saying that a live fixer an earlier run left is waited on, and its files formatted the same way, before the gate runs."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/sourceformat/step.go:19
    summary: "The comment on CommitMessage names the format step as its only maker, which is no longer true"
    fix: "Reword the comment to: \"CommitMessage is the message of a commit that holds only formatting.\""
---

The three goal points are built, and nothing found blocks the change.
The findings sit on the new formatting's failure and edge paths, one line of the reply's mark, and prose the change made stale.

### [MEDIUM] A failed formatting commit fails the call and blames the fixer

**Location:** `internal/gatecli/fixerformat.go:59`
**Issue:** `CommitRewrite` documents that `unlanded` means the caller puts the files back, and `Step.Run` does.
`formatFixerEdits` drops that result and returns true, so `settledTree` reads the files as dirty.
`uncommittedOutsideCardWork` then lists them as edits the cold fixer left uncommitted, and the exit becomes 1 after a passing re-run.
The function's comment says a failed commit "formats or commits nothing", and the change description says a formatting failure "never fails the call".

### [MEDIUM] A file a formatter changes unasked is left dirty

**Location:** `internal/gatecli/fixerformat.go:53`
**Issue:** `Outcome.Rewritten` holds only files of the request.
`Step.Run` calls `putBackUnasked` for any other file a program changed; the new code has no counterpart.
When a requested file was rewritten too, the call fails and blames the fixer.
When none was, the identity is not read again, and the stray change waits in the worktree for the card's commit.
`rustfmtRuns` passes no option that limits the program to the files given.

### [LOW] The guards judge the formatted tree instead of the fixer's

**Location:** `internal/gatecli/detachfixer.go:276`
**Issue:** With `var x = 1` at HEAD and `var x =1` as a card file's only uncommitted change, the formatting makes the path clean.
`cardWorkGone` then reports that the fixer committed or reverted the card's work, and the call exits 1.

### [LOW] A settled live fixer leaves the run's tree record stale

**Location:** `internal/gatecli/detachfixer.go:202`
**Issue:** The front wrote `tree.json` before the runner's formatting commit.
`treeChanged` in `internal/gatecli/detachfront.go` then differs from HEAD's tree, so a repeated call is told that the tree changed, and an ended run's result is not joined.
A fixer that commits during the wait already caused this; the formatting commit extends it to one that had finished.

### [LOW] The reply's mark can state a false result

**Location:** `internal/gatecli/detachfixer.go:46`
**Issue:** `fixAndRerun` appends the mark first and runs `appendFixerTreeFindings` after it.
A finding there raises the exit to 1 although the run above passed, so that run did not decide the result.

### [LOW] Three documents describe `gate.format` as it was

**Location:** `docs/languages.md:89`
**Issue:** The formatting now rewrites the implementer's uncommitted files after a red card gate, and the re-run can still fail and hand them back.
`docs/languages.md` tells the reader the opposite.
`internal/gateslot/doc.go` and `docs/overview.md` name only the row-end step for the key, while `template.yaml` and `config.go` name both.

### [LOW] The formatting of a live fixer's files is undocumented

**Location:** `internal/gatecli/detachfixer.go:170`
**Issue:** `fixAndRerun`'s docstring gained a sentence on the formatting, and `settleLiveFixer`'s did not, though it can now rewrite files and make a commit.
The package doc describes the formatting only between a red verdict and its re-run.

### [NIT] The comment on `CommitMessage` names one maker

**Location:** `internal/sourceformat/step.go:19`
**Issue:** `formatFixerEdits` commits under the same message.

## Focus questions settled

- **Test-count deferral:** not a defect.
  The batch's call exists: `RenderBatchPrompt` renders one `card` call over every card of the batch, and `batchGateCall` runs the same call through `verifytree.Verify`, which refuses a dirty tree.
  So a deferred count is judged at the batch's end, also for a batch that ends before the plan's last card.
  The last card is the last entry of the Card Index, so a plan built in another order can judge one card's count early, and never leaves a count unjudged.
- **The `uncommitted` input:** not a defect.
  It is true for any dirty path, unrelated ones included, and the batch's call over the clean tree still judges.
  An unread tree gives false, so the call judges the count itself.
- **Formatting file set:** `treeRecord.Tree` is HEAD's tree, so the tree diff holds exactly what the fixer committed.
  Deleted and renamed-away paths are passed over, and untracked files are listed one by one.
  F2 is the one way a file outside the set is rewritten.
- **Effect on the guards:** F1, F3 and F4.
  The commit is limited to its paths, so it takes in nothing the implementer staged.
  `gate.format` is honoured in `settleLiveFixer`, since the kit then holds no formatter.
- **Stale reply marking:** `note()` reaches output only in `fixAndRerun`, after the re-run's report.
  A later call that finds an earlier fixer prints no reply.
  Issue #535's case is the re-run's output beside a reply written before it, and the mark addresses that path; F5 is the one wrong statement.
- **Tests:** the re-run path and the count deferral are covered by assertions that fail without the change.
  No test covers the formatting in `settleLiveFixer` or a kit without a formatter; neither broke before nor is critical, so no test is asked for.

## Rejected

- Formatting every uncommitted file exceeds "the files a cold fixer edits" (`lens:code-scope`, LOW): the tree record holds only path names, so the code cannot tell which already dirty files the fixer edited; the goal's other option, a formatting check in the card gate, would reach the card's own files too, and the change description states the set.
- The `two-way` door is wrong because `gate.format` now covers more (`handler`): the key's values keep their sense, no setting is reinterpreted, and a revert of the landing undoes the effect.
- The notice stays in the report the cold fixer reads (`handler`): it says the call passes the count, and the time budget's notices stay there the same way.
