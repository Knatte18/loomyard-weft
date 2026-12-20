---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/loomcli/wiring_commitstatus_test.go#TestStatusCommitPathspec
    summary: "no row of TestStatusCommitPathspec holds an empty record directory any more, although its keep reason still says directories join only once they hold a file; the doc comment points at another package's rows instead"
    fix: "In `TestStatusCommitPathspec`, add one row with no want flag set whose setup only creates empty record directories with `os.MkdirAll`, at least `loomengine.LoomFrictionDir(loc)` and `shedrun.ArbiterAttemptDir(loc, shedrun.SelfRunID, 1)`. Delete the doc comment sentence `A directory counts once it holds a file at any depth, which the shedrun.HoldsFile rows pin for empty directories.` and write the first half alone: `A directory counts once it holds a file at any depth.` Unverified: that the new row fails when loomcli's presence check is replaced by a directory-exists check; no mutation was run."
    origin: handler
  - id: F2
    severity: LOW
    class: design
    location: internal/loomcli/checklist_test.go#TestRenderChecklist
    summary: "the loomcli fold commits drop rows and assertions from tests that exist at the base with no Loosened-Check trailer naming them"
    fix: "Add to a commit message of the range (a fix-round commit will do) one `Loosened-Check: <test> — <what was removed> — <measured cause>` trailer per test, or restore the rows. Instances read: (a) `TestRenderChecklist` in commit cb3ad9dc5, rows removed and the `wait` and `drive` inputs with them; the wait-note and driver-wait lines are still held by `TestChecklistPoll_WaitLineKeepsTheNoteText`, the other removed rows were not checked one by one, so check each against a kept row first and restore any no kept row runs; (b) `TestRenumberVerbs_Refusals` in cb3ad9dc5, the rows `remove: non-integer position`, `insert: position out of range`, `remove: at a done card`, `remove: at a batch begun and not terminal` and `remove: journal present`; the begun-card guard is the one in `runCardVerb`, which the kept insert rows run; (c) `TestParentReviewAnswerVerb`, the timed-out and not-sent rows, same refusal line as the kept done and no-parent rows; (d) `TestJoinPartsVerb`, `AnAbsentStatusIsRefused`, the `!found ||` case of `joinPartsVerb`. Then sweep the other loomcli fold commits (9932e5360, f9f9cd5f3, c55da2572) for removed table rows their trailers do not name, and name those too."
    origin: handler
  - id: F3
    severity: NIT
    class: consistency
    location: docs/research/no-fake-other-modules/loom-landing.md:61
    summary: "the shedfake row still lists resume_test.go, which no longer uses any fake the row names"
    fix: "In the `shedfake.Shuttle`, `SeatRunner`, `BurlerHalfRunner` row of the `loomrecipe` table, remove `resume_test.go` from the Test files cell."
    origin: lens:code-affected-set
  - id: F4
    severity: NIT
    class: consistency
    location: internal/planglyph/handle_test.go#TestCanonicalizeHandles_Rewrites
    summary: "the move to writeLanguagePlan left stray blank lines inside composite literals and argument lists"
    fix: "Remove the empty line that follows a `[]string{...}` card list inside a struct literal in `internal/planglyph/handle_test.go`, `drift_test.go` and `planglyph_test.go`, such as the one after each `cards:` value in `TestCanonicalizeHandles_Rewrites` and `TestDetectDrift_HandBuiltDelta`."
    origin: handler
---

No defect was found in the production code.
The two rule moves keep the base precedence, wrapping and read order, and every change traces to a decision of the record.

### [MEDIUM] Empty record directories are no longer tested in loomcli

**Location:** `internal/loomcli/wiring_commitstatus_test.go`, `TestStatusCommitPathspec`
**Issue:** Commit f9f9cd5f3 removed the empty-directory rows.
The only kept row with nothing to stage creates no directory at all, so nothing in the table tells a holds-a-file check from a directory-exists check.
The ledger's cover, `TestHoldsFile` in `internal/shedrun`, tests the helper and not which check `loomcli` calls for each record.
An empty directory named in the status commit's pathspec would reach git.
The doc comment also explains this test through another package's rows, which scribe's self-contained comment rule bars.

### [LOW] Rows removed from kept tests without a Loosened-Check trailer

**Location:** `internal/loomcli/checklist_test.go`, `renumber_test.go`, `parentreview_test.go`, `joinparts_test.go`
**Issue:** The rubric asks for a trailer for each assertion a test at the base loses, unless another test holds it no looser.
The ledger lists removed top-level tests only, so these rows appear in neither place.
For the instances under (b) to (d) a kept row runs the same branch, so the gap is the record, not the coverage.

### [NIT] Inventory row names a file that no longer uses its fakes

**Location:** `docs/research/no-fake-other-modules/loom-landing.md:61`
**Issue:** `internal/loomrecipe/resume_test.go` matches none of the row's names after the cut removed its seat-runner tests.

### [NIT] Stray blank lines from the fixture rewrite

**Location:** `internal/planglyph/handle_test.go`, `drift_test.go`, `planglyph_test.go`
**Issue:** The rewritten card lists are followed by an empty line inside the enclosing literal or block.

## Rejected

- Lens `code-affected-set`, finding 2 (the `fakeDriverPaneProbe` row lists `driverlaunch_test.go`): the file still builds `reedengine.DirectoryRow` literals and a `reedDriverDirectory` closure, both of which the row names.
- `loom-landing.md` names `fastDeadlineLoomConfig`, which no test declares: the name is absent at the merge base too, so the cut did not move or remove it.
- The removed refusal words of the `TestResumeVerb` rows: D2 asks for that removal and the `internal/loomcore` rows hold the words.

## Focus departures

- "Lost coverage: for deleted tests in each of the six packages, does a named kept row or flow assert the same rule?"
  I checked that every removed top-level test is named in the ledger.
  I did not verify the named row against the deleted assertions for `planparser`, `loomengine` or most of `loomrecipe` and `loomcli`.
- "Loosened checks: compare each Loosened-Check trailer's stated reason with the code"
  The trailers' reasons were not each compared with the code; the pass looked for unnamed removals, mainly in `loomcli` and `planglyph`.
- "D3 rigs" and "Test conventions in new and reshaped test files"
  Rigs got a name-based search for unread helpers and fixtures only, not a comparison of helpers doing the same job.
  Tier, parallelism and row-fact conventions were judged only in the files read for the other entries.
- No test or build was run in this round.
