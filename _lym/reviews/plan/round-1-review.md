---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/03-kept-parent-asks.md#TestParentAsks_KeptCopiesHelper
    summary: Card 3's tier0 test re-executes os.Args[0] with exec.Command, which tier0 bans, and makes the child body a test function, which PATTERN-test-speed forbids
    fix: "In card 3, drop the Create line `plan:internal/burlerengine_test#TestParentAsks_KeptCopiesHelper`, and add the Create line `plan:internal/burlerengine_test#TestParentAsks_KeptCopiesAcrossProcesses` -> `func TestParentAsks_KeptCopiesAcrossProcesses(t *testing.T)`, a tier1 test in a new tier1 file of the package such as `parentreview_integration_test.go`. Add `internal/burlerengine#TestMain` under **Edit:**; when the test's environment variable is set, TestMain runs the child body, which expires the named anchor's latest ask through `ExpireParentAsk`, and exits. Move the two-process row (record, answer here, expire from a second process, compare the copies) onto the new test. Keep the other three rows in the tier0 `TestParentAsks_KeptCopies` and cut its estimate to the in-process rows, about 0.1 s. Checked with `lym loom validate-plan --overlay` together with F2, F7, F8 and F9's target changes: no new blocking finding."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: lens:repo-invariants
    location: _lym/plan/07-finalize-index-row.md#internal/landingshed#Deps
    summary: Card 7 adds the nil-able func seams FindLanding, CommitTime and IndexRowBase to landingshed.Deps but edits neither envkit's LandingDeps nor nilLegal, so TestFullEnv_FillsEverySeam fails
    fix: "In card 7, add `internal/testkit/envkit#nilLegal` under **Edit:** and state in the Intent that it gains `Landing.FindLanding`, `Landing.CommitTime` and `Landing.IndexRowBase`, the seams whose nil keeps no landing record and writes no index row. `NilSeams` (`internal/testkit/envkit/envkit.go:918`) reports every nil func field not in `nilLegal` (`envkit.go:66`), and `TestFullEnv_FillsEverySeam` (`envkit_test.go:66`) asserts none. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/07-finalize-index-row.md#TestFinalize_IndexRowOverRealParents
    summary: Card 7's row for the 2026-11-26 criterion reverses its order (halt, then hand squash) on the false claim that a held parent runs no gate, and claims a landHeld landing the code never reaches
    fix: "In card 7, rewrite the `TestFinalize_IndexRowOverRealParents` row to the decision's order: the operator's hand squash of the task into the parent, then a Finalize pass whose `recordingGate` fails and halts, then a resume; assert the row names the squash commit. A held parent skips the gate only on the leads path (`internal/landingshed/finalize.go:633-648`); a run whose queue entry holds the failed outcome, which `keepOutOfBatches` (`finalize_queue.go:208`) gives a run whose fixer ran, goes through `mergeAndGate` (`finalize.go:685`). So the row reaches the gate after the squash by giving the run a fixer change or a failed queue outcome before that pass. Drop the clause saying the squash must follow the halt, and drop the claim that the resume lands through `landHeld`. Unverified: which fixture step of `newQueueHub` sets the failed outcome; read `queueHub` before writing the row."
  - id: F4
    severity: BLOCKING
    class: decision
    origin: lens:guard-reach
    location: _lym/plan/07-finalize-index-row.md#Finalize.writeIndexRow
    summary: The index row is written before the parent push is attempted, and a protected-branch refusal leaves Finalize Done with no lym loom resume, so the archived row names the discarded local merge and D5's protected-branch criterion is unmet in a real run
    fix: "This needs the parent's ruling. A protected refusal arrives through the parent's pusher after `pushParent` already answered Done (`internal/landingshed/finalize.go:1210-1246`). Its way forward is a hand pull request and `git reset --keep origin/<parent>` (`internal/fabricengine/pushclassified.go:610-618`), with no `lym loom resume`, so nothing runs card 7's `settleLanding` or `writeIndexRow` again. The card's row reaches the right commit only by calling Finalize again by hand. Choice (a): build a later re-settle. Name a step that runs once the parent's landing push resolves and before teardown's archive tag, such as Worktree-Teardown or the landing's ledger settle. That step re-runs the no-record rule over the reset parent, rewrites the landing record and the index row, and commits them in the run's records. Add that card and test it with the protected-refusal row driven through that step. Choice (b): accept the gap. Record an added entry that drops D5's protected-branch criterion, and cut the row from `TestFinalize_IndexRowOverRealParents`."
  - id: F5
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/03-kept-parent-asks.md#keepParentAsks
    summary: keepParentAsks reads every done ask's live report on every update and fails the update when one is missing, which breaks the tested re-ask after a dropped report (the shedadapters row on a previous round done whose report is missing)
    fix: "In card 3, change `keepParentAsks`: it copies a done ask's report only when the live file at `Report` exists. A done ask whose live report is absent keeps the copy that stands, written when the ask was answered, and the update goes on. State that the shedadapters row \"a previous round done whose report is missing asks\" (`internal/shedadapters/parentseat_test.go:255`, which drops the live report at `:294-297` and then records a new ask through `RecordParentAsk`) and the burlerengine gate row \"a done ask whose report is missing is a gate error\" (`internal/burlerengine/parentreview_test.go:666`) stay unchanged. A live report that exists but cannot be read, and a failed copy write, still fail the update. Correct the ImpactSummary claim that no caller changes."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/06-find-landing.md#Fabric.FindLanding
    summary: FindLanding walks the parent's whole first-parent history oldest first and runs one git merge-base --is-ancestor process per commit, so a long-lived parent costs one git spawn per commit it ever had
    fix: "In card 6, bound both rules to one list: the first-parent commits from the parent's tip down to base = `f.code.MergeBase(keptTip, parentTip)`, base included. A first-parent commit that has keptTip as an ancestor descends from base, so no commit below base can qualify; base itself qualifies only when it equals keptTip. Read the list with `f.code.Log(parentTip, gitrepo.LogQuery{FirstParent: true})`, stopping at base, then walk it oldest first for the ancestry rule and, when none qualifies, for the squash fallback. Compute the no-net-change test before the list, as the card already does. `TestFindLanding`'s rows stay as they are."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/09-report-landed.md#internal/reportcli/doc.go
    summary: The reportcli package doc lists every lym report verb, but card 9 names it only under Uses, so landed stays missing from it
    fix: "In card 9, move `internal/reportcli/doc.go` from **Uses:** to **Edit:**, and state in the Intent that its verb list adds `lym report landed` with its `--slug`, `--tag` and `--extract` flags. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/01-kept-directory.md#docs/overview.md
    summary: docs/overview.md's artifacts table lists each _lym subtree and its exclude passage names the records repository's .lym line, and no card adds _lym/kept or its .tmp-* exclude line
    fix: "In card 1, add **Extends:** `docs/overview.md`. State in the Intent that it gains a `_lym/kept/` row in its artifacts table (around line 170) and names the kept `.tmp-*` exclude line beside the records repository's `.lym/` exclude (around line 253). Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/02-landing-records.md#internal/shedrun/doc.go
    summary: shedrun's package doc lists the paths and records the package declares, and neither card 1's kept directory accessors nor card 2's landing record and index row are added to it
    fix: "In card 1, move `internal/shedrun/doc.go` from **Uses:** to **Edit:** and name the kept directory in its list. In card 2, move it from **Uses:** to **Edit:**, name the landing record and the index row, and add an **ImpactSummary:** line, which an Edit target requires, such as: new types and functions in shedrun and one package doc line; no existing caller changes. The overlay refused the card-2-only form: card 1 would then use a file a later card targets. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F10
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/plan/05-merge-returns-sha.md#TestClient_Calls
    summary: Card 5 widens the tier0 TestClient_Calls but states no tier0 estimate itself; only the overview's budget line gives its 0.05 s
    fix: "In card 5, append \"Adds under 0.05 s to a tier0 run.\" to the `TestClient_Calls` bullet, matching the overview's budget line."
---

### [BLOCKING] Card 3's two-process test spawns from a tier0 file

**Location:** `_lym/plan/03-kept-parent-asks.md`, its Test paragraph.

**Issue:** `TestParentAsks_KeptCopies` is tier0 in `parentreview_test.go` and re-executes `os.Args[0]`.
`cmd/lym/tierpurity_test.go` bans `exec.Command` in a file of tier0 tests, and `pattern/PATTERN-test-speed.md` says tier0 spawns nothing and that a child-process body is run by `TestMain`, never written as a test function.
`TestParentAsks_KeptCopiesHelper` is such a body.

### [BLOCKING] Card 7's new Deps seams break the envkit seam test

**Location:** `_lym/plan/07-finalize-index-row.md`, its `Deps` fields.

**Issue:** `NilSeams` walks `shedrecipe.Env`, `Landing` included, and reports every nil func field not in `nilLegal`.
The card adds `FindLanding`, `CommitTime` and `IndexRowBase` as nil-legal seams, but lists the envkit tests only under Uses and edits neither `envkit.LandingDeps` nor `nilLegal`.
So `TestFullEnv_FillsEverySeam` fails at the card's gate.

### [BLOCKING] Card 7 reorders the 2026-11-26 acceptance criterion on a false premise

**Location:** `_lym/plan/07-finalize-index-row.md`, the `TestFinalize_IndexRowOverRealParents` row on a hand squash and a gate halt.

**Issue:** The added entry's criterion is a hand squash, then a gate halt, then a resume.
The card runs the halt first, since "a parent already holding the work runs no gate", and says the resume lands through `landHeld`.
A held parent skips the gate only on the leads path (`finalize.go:633-648`).
A failed gate gives the run's queue entry the failed outcome through `keepOutOfBatches`, so the resume acts alone through `mergeAndGate` and never reaches `landHeld`.
The decision's order is reachable, and it is the order the kept-tip exception exists for: a resume whose task tip is the merge-in that followed the squash.

### [BLOCKING] The protected-branch landing archives a row naming the discarded merge

**Location:** `_lym/plan/07-finalize-index-row.md`, `writeIndexRow`.

**Issue:** The card writes the row before the parent's pusher pushes, reading D5's "after the parent push" as after the hand-off.
That keeps the row in Finalize's own records commit, which the focus asked to confirm, and it holds for every landing whose push succeeds.
A protected refusal arrives later, Finalize is already Done, and the refusal's way forward has no `lym loom resume`.
Nothing settles the record again before teardown's archive tag, so D5's protected-branch criterion cannot hold through the planned steps.
The card's row reaches it only by calling Finalize again by hand.
Choosing a later re-settle step, or dropping the criterion, is the parent's call.

### [BLOCKING] Card 3's copy step fails every update after a dropped live report

**Location:** `_lym/plan/03-kept-parent-asks.md`, `keepParentAsks`.

**Issue:** The card copies "the report of every ask number in the record whose `Report` is set, read from that path", and a failed copy fails the update.
A done ask whose live report is gone while the record stands is a state the code handles today.
The parent seat asks again, which the shedadapters row "a previous round done whose report is missing asks" pins through `ParentReviewFilesOf`, the constructor card 3 makes set `Kept`.
Under the card, that re-ask's `RecordParentAsk` fails and the test breaks, while the ImpactSummary says no caller changes.

### [MEDIUM] FindLanding's ancestry walk is unbounded

**Location:** `_lym/plan/06-find-landing.md`, `FindLanding`.

**Issue:** The ancestry rule walks the whole first-parent history of the parent oldest first.
`IsAncestor` runs one `git merge-base --is-ancestor` per commit (`internal/gitrepo/ancestry.go:21`).
Every commit below the merge base of the kept tip and the parent fails the test, so the cost grows with the parent's age, not with the run.
The squash fallback is already bounded by that merge base; the ancestry rule can use the same bound.

### [LOW] reportcli's package doc misses the new verb

**Location:** `_lym/plan/09-report-landed.md`.

**Issue:** `internal/reportcli/doc.go` lists the group's verbs, and card 9 names it only under Uses.

### [LOW] docs/overview.md misses the kept directory

**Location:** `_lym/plan/01-kept-directory.md`.

**Issue:** The artifacts table lists each `_lym/` subtree, and the exclude passage names the records repository's `.lym/` line.
No card adds `_lym/kept/` or its `.tmp-*` exclude line there.

### [LOW] shedrun's package doc misses the kept directory and the two records

**Location:** `_lym/plan/02-landing-records.md`.

**Issue:** `internal/shedrun/doc.go` lists what the package declares, and cards 1 and 2 list it only under Uses.

### [NIT] Card 5 states no tier0 estimate

**Location:** `_lym/plan/05-merge-returns-sha.md`.

**Issue:** `TestClient_Calls` is tier0 (`internal/pullrequest/client_test.go:166`), and the card widens it without the estimate the rubric asks of the card; the overview carries it.

## Rejected

- The guard-reach lens noted that the `.tmp-*` input of card 1's `TestPathsOutsideRunRecords` row is a path the status read never hands over; the lens itself judged it harmless, and it is no finding.
- The guard-reach lens rated the dropped-report gap in `keepParentAsks` MEDIUM; it is kept as F5 at BLOCKING, since the card's change fails an existing shedadapters test row.
- The repo-invariants lens rated the reportcli doc gap MEDIUM; it is kept as F7 at LOW, since it is doc text only.

## Notes on the focus

- Card 7's call sites exist as the card names them.
  `landUnderLock` discards the `fabriclayout.MergeResult`, whose `AlreadyUpToDate` field the settle needs (`finalize.go:722`), and reads the head right after it.
  `mergeOnGitHub` has a success point before the parent fetch (`finalize_pr.go:533`).
  `landHeld` calls `ownLandingCommit`, and `landPrefix` knows `own`.
  `pushParent` calls `handedOverStop` before both `pushRecords` and `LandLocally`.
- The tier0 estimates add to about 2.2 s, well under the 60 s budget; F1 lowers card 3's share.
- Card 1's exclude line `**/_lym/kept/**/.tmp-*` matches the `.tmp-` prefix `fsx.AtomicWriteBytes` gives `os.CreateTemp`, which every kept writer reaches through `internal/state`.
  The kept names agree across cards 1, 2, 3, 4, 7 and 9.
- Card order holds: each card's plan glyphs name earlier cards' targets.
