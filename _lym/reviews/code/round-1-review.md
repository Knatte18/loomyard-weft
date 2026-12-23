---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/no-fake-other-modules.md:8
    summary: "The diff removes two stand-ins this study lists with the verdict `real`, but updates neither the study's outcome nor its index entry, which PATTERN-research-preamble requires in the same change."
    fix: "In the `outcome` of docs/research/no-fake-other-modules.md, add a clause after the one on `internal/dobbyengine`, `internal/battencli` and `internal/battenshed`: the tier0 test cut of `internal/fabriccli` removed the hand-built removal results of its remove-fields test and the marshalled hibernate request, while `anchorFake` and the fake seams of `TestRemover` still stand. Add the same clause to the study's entry in docs/research/README.md (lines 628-631). Keep `status: acted-on`, and leave the inventory rows in docs/research/no-fake-other-modules/fabric-batten.md as they are, since the pattern keeps the rest of a report unchanged."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/test-cut-fault-study.md:7
    summary: "The study and its index entry still say that nothing has acted on it, though this cut applies the two additions the study asks for, so PATTERN-research-preamble requires both to be updated in this change."
    fix: "In docs/research/test-cut-fault-study.md set `status: acted-on` and rewrite `outcome` to say that the tier0 test cut of `internal/fabriccli` (`cut-fabriccli-tier0`) was made under the keep rule with the study's two additions, and that the two rows that close W10 in `internal/websterengine` are still to be added. In docs/research/README.md line 633 replace the outcome with the same statement; it must not open with the word open, since an acted-on entry opens with no status word. Change nothing else in the report."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabriccli/anchor_test.go:264
    summary: "The kept wait test passes even when the anchor move ignores a dobby's pass in flight, because the fake reports a view action during every reading that reports a pass."
    fix: "In `anchorFake.deps` in internal/fabriccli/anchor_test.go, make `ViewActions` report its action only while `f.polls >= f.passPolls && f.polls < f.passPolls+f.viewPolls`. The wanted call list stays as it is: two waits for the pass, then one for the view action. Traced by reading only: without the pass check the list then holds no wait, and without the view-action check it holds two. Unverified by a run: that the subtest fails once either check in `moveAnchor` is broken."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/fabriccli/remove_test.go:39
    summary: "No kept test shows that `lym fabric remove` removes an ended run's pair locally; a break there sends it through the ordinary removal, which can clear or rewrite the board claim and takes the origin steps."
    fix: "Add two rows to the table of `TestRemover` in internal/fabriccli/remove_test.go: one with `report: entry(fabriclayout.EntryEnded)`, and one with `gone: true` and `local: localReading{done: true}`. Both want `&pairteardown.Request{Slug: \"s\", Force: true, Local: true, Verdict: fabriclayout.EntryEnded, RefuseWhenBusy: true}`. In _lym/landing/summary.md, name the ended pair in the `TestRemover` bullet and under the cases kept beyond the planned list, with its risk, a wrong board record, and set the test-line figure to the new count."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/fabriccli/anchor_test.go:285
    summary: "No kept test shows that an anchor move stops when the pass read, the parent lock or the end of the dobbies fails; the fake lost the three error fields, so a move that goes on without the lock or beside a live dobby lands unseen."
    fix: "In internal/fabriccli/anchor_test.go give `anchorFake` the error fields `passErr`, `lockErr` and `endErr` back, returned by `PassInFlight`, `AcquireParentLock` (with a nil release) and `EndDobbies` (with no ended dobby). Add one subtest to `TestChangeAnchor` with a row for each, moving the acting beam with `anchorRequest{Set: \"sub\"}`. Each row wants `errors.Is(err, cause)` and no `apply` in `f.calls`. `fail` wraps the cause with `%w` on the standing-record path these rows take, since the fake's record stands after `Begin`. In _lym/landing/summary.md, name the case among those kept beyond the planned list, with its risk, work lost to a move that runs beside a live dobby or another holder of the lock, and set the test-line figure to the new count."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:33
    summary: "The row for `TestCommand_RefusesBeforeAnyHubWork` points to `TestSandboxedRoleGuard` for the path-flag refusal, but that test stops at the role guard and never reaches the deleted refusal."
    fix: "In the `What goes` table of _lym/landing/summary.md, rewrite the second cell of the `TestCommand_RefusesBeforeAnyHubWork` row to say that no kept test drives these refusals through their verbs: the worktree-context refusal of a verb other than `push`, the usage refusals of `clone` and the extra argument of `merge --continue`. Say that the loss is accepted because each only stops a malformed call, and that `internal/fabriccore`'s clone table still holds the rules for `--single-repo` and `--discard-work`. Drop the mention of `TestSandboxedRoleGuard`."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:56
    summary: "The change description says the changed tier0 tests were not run, but they have been run on this tree and pass."
    fix: "In the `## Not run` section of _lym/landing/summary.md, delete the sentence that says the changed tier0 tests are compiled and vetted but were not run. Keep the sentence that no fault was put into the code, unless the fixer does so while fixing F3 to F5."
---

The cut follows the planned list closely, changes no production code and leaves the hub flows alone.
I ran the package's tier0 tests on this tree: 44 passed, none failed.
Two research records must be updated in this change, and three guards in the kept tests are weaker than the keep rule allows.

### [BLOCKING] The stand-in study is not updated for the stand-ins this change removes

**Location:** `docs/research/no-fake-other-modules.md:8`, `docs/research/README.md:628`

**Issue:** `docs/research/no-fake-other-modules/fabric-batten.md` lists the removal-result literals of `removefields_test.go` and the marshalled request of `hibernatedaemon_test.go`, both with the verdict `real`.
The diff removes both.
`PATTERN-research-preamble` asks a change that acts on a study to update its preamble and index entry in the same change, and the decision record's constraints say the same of a part that removes a standing fake.
The outcome already holds such a sentence for the cut of the dobby and batten packages.
It is BLOCKING because every violation of a listed constraint is.

### [BLOCKING] The fault study still says nothing has acted on it

**Location:** `docs/research/test-cut-fault-study.md:7`, `docs/research/README.md:633`

**Issue:** The study's verdict is to keep the rule with two additions.
The board entry adopts both under "Changes to D2", and this diff is the first change made under them.
Both the study and its index entry read "open; nothing has yet acted on the study", which is false once this lands.
The gap the study found, W10, is still open: `MergeInProgress` in `internal/websterengine/gitfake_test.go` still always answers false.

### [MEDIUM] The wait test cannot tell a missing pass check

**Location:** `internal/fabriccli/anchor_test.go:264`

**Issue:** With `passPolls` 2 and `viewPolls` 1, `PassInFlight` reports a pass at readings 0 and 1, and `ViewActions` reports an action at readings 0, 1 and 2.
If `moveAnchor` ignored passes, the view action alone would still give three waits and the same call list.
The old test told the two apart by the logged notes, which the fake now discards.
The change description keeps this case because ending a dobby during a pass loses work, and no other test drives the verb's wait for a pass.

### [MEDIUM] The ended verdict of a removal has no test

**Location:** `internal/fabriccli/remove_test.go:39`

**Issue:** `remover.run` sends an `ended` entry to a local removal, which never reads or writes the board.
`removeVerdict` gives that verdict from the reconcile report, and from a local `done` reading when the worktree is gone.
Every row for it is deleted, and the kept rows cover `owned_elsewhere` alone.
If `ended` fell through to the ordinary removal, `RemovePair` would settle the board claim: a local board still showing a run status could be cleared to a draft, though origin reads the run as ended.
That is the wrong-record risk "Changes to D2" adds, and that section wins over D5's list.
The change description does not name the loss.

### [MEDIUM] Nothing shows that a failed lock or dobby end stops the move

**Location:** `internal/fabriccli/anchor_test.go:285`

**Issue:** `moveAnchor` must stop when the pass read, `AcquireParentLock` or `EndDobbies` fails.
The deleted rows `ThePassWaitFails`, `TheParentLockFailsAfterBegin` and `TheDobbyEndFailsAfterOneDobbyEnded` drove those stops, and `anchorFake` lost the fields that set them.
A move that went on would re-root the records branch without the lock, or while a dobby still writes to it.
The kept wait test covers only the order of steps that succeed, and `TestCommand_Anchor` makes none of them fail.
The restarts and wording those rows also checked may stay deleted.

### [LOW] The change description names the wrong cover for a deleted refusal

**Location:** `_lym/landing/summary.md`, row `TestCommand_RefusesBeforeAnyHubWork`

**Issue:** The deleted rows checked "subcommand requires a worktree context", which `weft_verbs.go:89` gives any caller.
The path-flag cases of `TestSandboxedRoleGuard` are refused earlier, by the role guard, and never reach that line.
"Changes to D2" asks for the kept test that drives the same refusal through the same verb, and there is none.
None of these refusals guards a listed risk, so the text needs correcting and no test is needed.

### [LOW] The change description says the tests were not run

**Location:** `_lym/landing/summary.md`, section `Not run`

**Issue:** The section says the changed tier0 tests "were not run while this was written".
They pass on this tree, and no changed test is listed as left unrun, so the line misleads a reader about what is left to check.

## Rejected

- **The reading of the hibernate request has no test (code-scope, MEDIUM).** D5 lists the hibernation-liveness tests under Goes, and a row of `TestChangeAnchor` still drives the refusal through the verb, which is what "Changes to D2" asks. The change description states the loss. No listed risk was shown: `Carrier.Tick` takes up a pending request that no live process carries, so a restarted dobby can pick it up.
- **The commit message says `TestRemoveVerdict` had 15 rows, and it had 14 (code-affected-set, NIT).** True, but a commit here is never amended, so no change to the diff can fix it.
- **The path-flag claim in the commit message (part of code-affected-set's finding 3).** The same limit applies; F6 corrects the change description instead.
- **The `Loosened-Check` lines give row counts, not measured causes (handler).** The answer key asks for these deletions, and each line names what the deleted rows checked.
- **The settling of a pending teardown record lost its rows (handler, from the focus).** `TestCommand_RemoveScenario` drives the settling through the verb, and `SettleGonePairTeardown` pushes the archive tags before it drops a record.
- **The skipped-remote text lost its assertion (handler, from the focus).** It is an output field; the request that drops the remote step is still compared whole.
- **`docs/benchmarks/test-redundancy.md` names four deleted tests (handler).** It is the generated output of an earlier measurement, and the change description says it is left as it was.
