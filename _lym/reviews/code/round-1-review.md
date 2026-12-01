---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    location: internal/fabricengine/anchormove.go:59
    summary: "The rules of anchormove stay in the engine: moveWeftContent and requireAbsent decide which names move, what is refused and what is committed, with no core rule or row"
    fix: "Move the decisions of moveWeftContent into internal/fabriccore (anchorchange.go or a new anchormove.go): skipping the .lym name in the tracked-name loop, tracked versus staged-only (which decides the commit pathspec), the occupied-destination refusal and its wording, and the commit message. The engine keeps PathTracked, the staged-diff read, the Lstat calls, git mv, the renames, the marker write and the commit, and asks the core. Keep every message byte for byte and each error a plain error (not *fabriccore.Refusal). Keep the order of reads, so that a refusal still stops before the next name is read and no git process is added. Keep the mutation entries, the seams.runFail points and the moveWeftContent signature, which anchorchange.go and addanchor.go both call. Add tier0 table rows in internal/fabriccore for each decision, and name the rules in internal/fabriccore/doc.go and internal/fabricengine/doc.go."
    origin: lens:code-scope
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/fabricengine/anchorchange.go:465
    summary: "When an integration's upstream read fails and an undo step also fails, moveWeft takes the undo step's error as the cause, so the original cause is lost"
    fix: "In moveWeft's runner wrapper, never set cause from an undo step: keep a local flag that is set when an action of kind fabriccore.ActionMovePathsRestore runs, and assign cause only while it is unset. The branch below then takes cause from c.facts.FetchedUpstreamErr or undo[0].Action.Message, and the error again reads `<original cause>; undoing the change failed: <undo error>; ...` as at the merge base. Add an engine test in anchorchange_integration_test.go that re-runs a standing integration record with an empty U where the upstream read fails or finds none, once with a clean undo (Apply returns landed false and that cause) and once with a failing undo step (the error names both). No such engine test exists today. Unverified: that a hub fixture can produce the missing upstream together with a failing undo step through the existing seams, and that the test fails against the current code."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: design
    location: docs/research/speed/fabric-core-remeasure-2026-12-01.md:14
    summary: "The remeasure doc calls 67f6a9c60 the final code of the restructure, but later commits of the range change fabric's code and tests, so its figures do not describe the final tree D10 asks for"
    fix: "After every other finding of this round is fixed, measure both sides again in one session on the final tree under the doc's own protocol, and replace the after commit, times, runs table, receiving packages, fixtures, gate scope, test lines, the machine block's date and every figure of `Answer in brief`. The test-line table is already wrong at the current tree: internal/fabricengine 49,347, internal/fabriccore 9,251, internal/fabriccli 7,888, together 67,635, against the doc's 49,530, 8,949, 7,841 and 67,469. The live-state matrix was cut to one anchor after the measured commit, so the 35 percent verdict is stale too. Unverified: that a checkout of d87a9ce24 for the before side is still available to the fixer; without one, the doc must at least stop calling 67f6a9c60 final and name the later commits its figures leave out."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: scope
    location: internal/fabriccore/commit_test.go:1
    summary: "This part grows fabric's test lines by 604 (67,031 to 67,635), against the added entry that every part shrinks the fabric test code it touches"
    fix: "site not found — the location names one of the files that carry the growth. Cut fabric test code until the part is a clear net reduction over internal/fabricengine, internal/fabriccore, internal/fabriclayout, internal/fabriccli and internal/testkit/fabrickit: delete engine tests and rows whose rule a new core table now holds, and core rows that repeat each other, keeping each rule at the lowest tier that can check it. The fixer must find these candidates; none is verified here. Name each deleted test and its holder in the commit message, with a Loosened-Check trailer carrying a measured cause for each removed assertion no other test holds."
    origin: handler
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/fabricengine/recordslayout_integration_test.go:122
    summary: "TestOriginNamespaceAt is loosened with no Loosened-Check trailer, and no test now fails if originNamespaceAt passes the wrong originMissing or claim to the core"
    fix: "Give the two kept rows back a short distinguishing substring beside the errors.Is(err, ErrRecordsLayout) check: for OriginRemoved assert the error contains `but it has no origin remote`, and for OnlyABranchMergeSettingLeft assert it contains `holds the upstream setting branch.main.merge refs/lym/heads/main` and `no origin fetch refspec maps`. This restores the strings import. For the rows that stay removed (default refspecs, FetchRefspecUnset, CodeFetchRefspec), add a `Loosened-Check: TestOriginNamespaceAt` trailer to the fix commit that names them, the core rows of TestRecordsLayoutRules that hold their rules, and a measured cause. Unverified: that the restored assertions fail when originMissing is inverted."
    origin: lens:code-tests
  - id: F6
    severity: MEDIUM
    class: design
    location: internal/fabricengine/treeanchor_integration_test.go:31
    summary: "Two assertions are removed with no successor and no measured cause: treeAnchor answering the fallback, and AnchoredFileAt answering not found for an absent path"
    fix: "Re-add the row `{\"NoWiredNameAnswersTheFallback\", map[string]string{\"docs/readme\": \"x\"}, fallback, false}` to TestTreeAnchor (the fallback const is still declared there). In committedfile_integration_test.go, beside the older-commit read, assert that fabricengine.AnchoredFileAt(l, shas[0], \"_lym/never.txt\") returns found false and a nil error. Unverified: that each assertion fails once the branch it covers is broken."
    origin: lens:code-tests
  - id: F7
    severity: LOW
    class: design
    location: internal/fabriccore/anchorchange_test.go:790
    summary: "No row sets AnchorChangeFacts.LymErr, so neither the apply rule's nor the rollback's failed-look branch is tested"
    fix: "Add two rows to TestAnchorChangeFlow: an AnchorApplyRule row over a landed standing move with LymErr set, wanting the forward ActionLymDirMove; and an AnchorRollback case over a move with LymErr set and NewLym false, wanting restore, the backward .lym move, rewire and record removal."
    origin: lens:code-tests
  - id: F8
    severity: NIT
    class: consistency
    location: internal/fabricengine/livestate_doc_test.go:86
    summary: "The one-anchor edit left four sabotage rows reading `\"backend\" --Pull`-style, and a verbs comment still says `at either anchor`"
    fix: "In livestate_doc_test.go put the space back after `--` on the four rows at lines 86, 89, 95 and 122. In livestate_verbs_test.go, in the clone-reset Expect comment, drop `, at either anchor`."
    origin: lens:code-affected-set
  - id: F9
    severity: NIT
    class: design
    location: internal/fabricengine/anchorchange.go:607
    summary: "The anchor rollback now also fails, and keeps the record, when inspecting .lym under the old anchor errors; at the merge base it inspected only the new anchor"
    fix: "In AnchorChange.rollback, and for the under-lock read that precedes an undo, make a failed look at the old anchor's .lym not block the undo: set NewLym and LymErr for the undo from lymDirPresent(c.weftPath, c.to) alone. For the under-lock path this needs the undo to tell the two looks apart, for example a separate NewLymErr fact that AnchorRollback and its runner read. Unverified: that any test can provoke an error on the old anchor alone."
    origin: lens:code-correctness
---

The anchor change and commit flows keep their step order, lock spans and message bytes on the paths traced, apart from F2 and F9.
Both declared PATTERN changes landed with the declared text.
The two import guards match D12 and D13 as worded; no fabric package has a test subdirectory the shallow scan would miss.

### [BLOCKING] anchormove's rules did not move to the core

**Location:** `internal/fabricengine/anchormove.go:59`
**Issue:** The record's goal names `anchormove` among the concerns whose rules move to `internal/fabriccore`,
and the declared `PATTERN-fabric-core` says rules live only in `fabriccore`.
The range's only change to the file is the `weftLockFail` field.
`moveWeftContent` runs as one opaque `ActionWeftContentMove` runner that reads git and decides inside the executor, which D3 also rules out.

### [MEDIUM] An undo failure replaces the integration's cause

**Location:** `internal/fabricengine/anchorchange.go:465`
**Issue:** The runner wrapper records the first error of any runner, undo steps included.
When the upstream read is what failed, no forward action has an error, so a failing undo step becomes `cause`
and `undoError` prints that error twice.
The merge base printed the read error or the missing-upstream message first (D5).

### [MEDIUM] The remeasure doc measures a tree that is not final

**Location:** `docs/research/speed/fabric-core-remeasure-2026-12-01.md:14`
**Issue:** `857ea707d`, the doc, precedes `26fecb91e`, `868a680d5`, `427e6ebf9` and `955e50286` in the range.
These move more rules, change fabric's tests, halve the live-state matrix and add the guards.
D10 asks for the final tree, and the doc says it measured it.

### [MEDIUM] Fabric's test code grows in this part

**Location:** `internal/fabriccore/commit_test.go:1`
**Issue:** Counted over the test files of the four fabric packages and every Go file of `fabrickit`,
the merge base holds 67,031 lines and HEAD 67,635.
The added entry "The restructure cuts fabric's test code" says review raises a part whose test code grows.

### [MEDIUM] TestOriginNamespaceAt is loosened without a trailer

**Location:** `internal/fabricengine/recordslayout_integration_test.go:122`
**Issue:** The kept rows assert only the sentinel, and no commit of the range carries a `Loosened-Check:` trailer for the test.
The core table holds the wording of each message, not the engine's choice between them.

### [MEDIUM] Two engine assertions removed with no successor

**Location:** `internal/fabricengine/treeanchor_integration_test.go:31`
**Issue:** `TestAnchorRules` asserts `found=false`, not that `treeAnchor` returns its fallback,
and nothing asserts `AnchoredFileAt`'s absent path.
The two trailers that name these removals give a description of the gap, not a measured cause.

### [LOW] The failed-look branches of the anchor rules are untested

**Location:** `internal/fabriccore/anchorchange_test.go:790`
**Issue:** `AnchorApplyRule` and `AnchorRollback` each branch on `LymErr`, and deleting either clause fails no row.

### [NIT] Stale or mangled live-state comments

**Location:** `internal/fabricengine/livestate_doc_test.go:86`
**Issue:** The re-anchoring edit ate the space after `--` on four rows, and one comment still speaks of two anchors.

### [NIT] The rollback looks at one more directory than before

**Location:** `internal/fabricengine/anchorchange.go:607`
**Issue:** `recordLymDirs` looks under the old anchor first and returns its error,
which the undo's `.lym` step then reports; only an unusual filesystem fault reaches it.

## Rejected

- Plan card 6 asks `TestSlugRecordsTags` to drop its ordering assertions (lens:code-tests, aside): its rows list one tag each, so no ordering assertion was found to drop.
- Plan card 6 asks `TestCommittedAnchoredFile` to drop its history row (lens:code-tests, aside): the commit keeps it as the one test of `CommittedAnchoredFileHistory`, which the added test-cut entry allows.
- `export_test.go` gains helpers while the goal asks it reduced (lens:code-scope, inside its test-growth finding): the new ones are seams the new flow tests use; the growth itself is F4.
- No engine test resumes an integration with no recorded tip (lens:code-tests): merged into F2, whose fix adds that test.
- Warp HEAD is re-read after a failed warp commit (handler): the read is in-process and starts no git process, and the result is unchanged.
- `TestMoveInProgress`'s trailer says no test asserts a weft without a record (handler): `internal/hubgeom/dobbygeom_test.go` asserts it, so no guard is lost.
