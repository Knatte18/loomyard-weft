---
verdict: APPROVED
findings:
  - id: F11
    carries: F5
    severity: MEDIUM
    class: design
    location: internal/gatecli/green.go#formattedCarries
    summary: The arbiter's ruling arbiter-r1-bc9b1c is not carried out; formattedCarries still sets RanOnTree false on every copy, so Finalize's exact-tree gate key runs every tier again on a tree that formatting alone changed.
    fix: "Carry out ruling arbiter-r1-bc9b1c. In internal/gatecli/green.go formattedCarries, change `held.Tree, held.Commit, held.RanOnTree = start.tree, start.commit, false` to set only Tree and Commit, so each copy keeps the RanOnTree of the entry it copies; greenRecord.covered (same file) skips an entry under exactTree only when RanOnTree is false, so a copy of a pass run on the earlier tree then counts for Finalize, and a copy of an inert carry still does not. Correct the doc comments to match: formattedCarries' third sentence (a copy keeps whether a run passed on the tree it copies from, and none is written to a record), the exactTreeOnly field comment (it also takes a pass carried over format commits from a tree a run passed on), the openGreen comment line on the formatted-trees record, and the paragraph in internal/gatecli/doc.go that says a formatted carry is never a run on the tree and that Finalize's gate key does not take it. In internal/gatecli/green_test.go, in the subtest \"a pass carries to a tree formatting alone made from its tree, never as a run on it\", rename it to match and change its assertions: the carried whole entry has commit c2 and RanOnTree true, and covered(fingerprint, \"formatted\", \".\", nil, nil, true) returns it. Add to the same subtest a second recorded entry for another tree that is an inert carry (RanOnTree false) with its own RecordFormatted pair, and assert the exact-tree lookup of its formatted tree returns nil. Unverified: that the changed assertions fail once formattedCarries is broken again; check by setting RanOnTree back to false and seeing the subtest fail. Then correct _lym/landing/summary.md: the Green carry bullet's last sentence and the Tests bullet for internal/gatecli, which both claim the exact-tree lookup does not take the carry."
  - id: F12
    carries: F6
    severity: MEDIUM
    class: decision
    location: internal/testkit/gofmt_test.go
    summary: The Loosened-Check trailer for the removed TestGofmt_ModuleFilesAreFormatted gives a reasoned cause and no measured one; the arbiter's ruling arbiter-r1-fb5b4b keeps the removal as it is, but no added decision-record entry is listed that would let this round close the held finding.
    fix: "No change to the target: ruling arbiter-r1-fb5b4b in the decision record's Rulings section says to keep the removal and its trailer as they are and leaves no fixer work. Defer to the run's parent, who closes the held finding by recording that ruling as an added entry the next round can quote; the fixer changes nothing for it."
prior:
  - id: F1
    status: resolved
    answer: implementerEntry and samplerSessionEntry wrap their producers in loomshed.WithFormatStepOnDone through formatWhenDone, so arras Weave and sampler Sampler-Session format after the producer returns Done and before the next row; darn's Darn-Write and every Code-Burler-Fix and HardenFix verify gate are wrapped through resolvePlainGateClosure.
  - id: F2
    status: resolved
    answer: Step.Run now puts the rewritten bytes back and unstages them on a headTree error, on a StageAndCommit error that left HEAD's tree unmoved, and on committed=false, logging the last at Warn; the tier1 subtest AFailedCommit_LeavesTheWorktreeAsItFoundIt covers the commit failure.
  - id: F3
    status: resolved
    answer: Env.FormatStep returns the notes, and formatArrival.tell posts them as one line through Env.NotifyParent, which wiring.go sets to orchcli.NotifyParent; a step error is logged and never changes the gate result or the row's verdict.
  - id: F4
    status: resolved
    answer: The go-format entry carries the skip predicate underTestdata, and TestFormat's row GoFileUnderTestdata_IsAFixtureLeftAsItIs checks the file stays as it is and is not reported rewritten.
  - id: F5
    status: open
  - id: F6
    status: open
  - id: F7
    status: resolved
    answer: docs/overview.md now says of a row with no in-process formatter.
  - id: F8
    status: resolved
    answer: internal/loomshed/doc.go's verify-gate paragraph names WithFormatStep and WithFormatStepOnDone and says a failed step fails neither.
  - id: F9
    status: resolved
    answer: ruffTool picks .venv/Scripts/ruff.exe on windows and .venv/bin/ruff elsewhere, each a named value, and names the chosen path in the note.
  - id: F10
    status: resolved
    answer: The change description's Blast radius line reads run.
---

### [MEDIUM] The format carry still never counts for Finalize, against the arbiter's ruling

**Location:** `internal/gatecli/green.go#formattedCarries`

**Issue:** Ruling arbiter-r1-bc9b1c put F5 in scope and named the change: keep `RanOnTree` from the copied entry, so Finalize's exact-tree lookup takes a pass run on the tree the format commit started from.
The code at HEAD still assigns `held.RanOnTree = false` in `formattedCarries`.
`greenRecord.covered` skips any entry with `RanOnTree` false when `exactTree` is set, so Finalize's gate key runs every tier again on a formatted tree.
The `green_test.go` subtest still asserts the old behaviour, and the doc comments in `green.go` and `internal/gatecli/doc.go` still describe it.
The change description's Green carry and Tests bullets also claim it.
This is carried from F5 with class `design`, since the ruling made it fixer work.

### [MEDIUM] Removed gofmt check's trailer has no measured cause (held, settled by ruling)

**Location:** `internal/testkit/gofmt_test.go`

**Issue:** The prior-findings rules close a held finding only by quoting the title of a listed added decision-record entry, and the round lists none.
The decision record's Rulings section does hold arbiter-r1-fb5b4b, which keeps the removal and its trailer and leaves no fixer work.
The rubric says a ruling settles a finding, and the review format says a held finding stays open without a listed added entry.
These two disagree, so the finding is carried as `decision` with no change to the target.
The parent closes it by recording the ruling as an added entry.

## Focus answers

- **Build rows format before the next row, even when the review approves at once.**
  Yes.
  `LoomBuildEngines` names Implementer, DarnWrite, BeamAwait, SamplerSession and HardenFix.
  Implementer (arras Weave) and SamplerSession now wrap the producer in `WithFormatStepOnDone`, which formats only after the inner producer returns Done.
  DarnWrite's and HardenFix's verify gates go through `resolvePlainGateClosure`, which wraps them in `WithFormatStep`.
  BeamAwait hands the work to a child run, which formats in its own rows.
  So the Drift-Verify and Code-Review rows read the formatted tree whether or not Code-Burler-Fix runs.
  Webster's own verify gate is not wrapped.
  Webster's fix-commit checks (`fixRejection`, `earlierPreFixHead`, `recordGatePass` in `internal/websterengine/verifygate.go`) run inside its gate while the run is live.
  The pending-audit evidence rule in `internal/websterengine/doc.go` applies only while a correctness finding is pending, and such a run stops Stuck, never Done.
  A commit made after Done therefore trips none of them.
  No defect found.
- **Step.Run leaves the tree as it found it on each failure path.**
  Yes for each path the focus names: a headTree error, a StageAndCommit error with HEAD's tree unmoved, and committed=false all call `putBack`.
  A StageAndCommit error after a commit landed leaves a clean tree with the rewrite committed.
  The one remaining gap is narrow: StageAndCommit fails and the following `headTree` read also fails, so the files are not put back.
  The wrapped gate's clean-tree check would then fail the arrival.
  This needs two git failures back to back, so I raise no finding in this incremental round.
- **Skip notes reach the row's output without failing the gate.**
  They reach the run's parent: `formatStepOf` returns `report.Notes`, and `formatArrival.tell` posts them through `Env.NotifyParent`, which `wiring.go` sets to `orchcli.NotifyParent`.
  Each note is also logged.
  `WithFormatStep` returns an error only when the merge base read fails, and the inner `NewVerifyGate` already returns the same error on that read.
  `WithFormatStepOnDone` never changes the verdict.
  No defect found.
- **go-format leaves testdata alone, and a TestFormat row covers it.**
  Yes: `underTestdata` is the go-format entry's `skip` predicate, and the row `GoFileUnderTestdata_IsAFixtureLeftAsItIs` checks the file is neither rewritten nor reported.
