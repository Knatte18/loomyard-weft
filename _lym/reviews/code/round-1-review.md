---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/add.go#Add
    summary: "The trim of Add's doc comment deletes the engine's own error contract (the *ErrAdoptLocalCheckedOut, *ErrRecordsWorktreeNotPair, *ErrNotLive/ErrPairNotLive and ErrBranchExists refusals, refused before any mutation) and the opts.Parent fork contract; the record licenses cutting doc narration of core rules only, and the change description claims each symbol keeps its contract"
    fix: "In internal/fabricengine/add.go, in the doc comment of `func (t *Topology) Add`, restore these lines verbatim from the base commit 31dc1eae. (1) After the line `// A rollback restores neither the ref nor the setting.`, add the five lines: `// An existing local warp branch is refused with ErrBranchExists, unless opts.AdoptLocal adopts it.` / `// With opts.AdoptLocal, Add refuses before any mutation a warp branch checked out in another worktree.` / `// It also refuses a records branch checked out in another records worktree.` / `// Both refusals are *ErrAdoptLocalCheckedOut, which names the worktree and the way forward.` / `// A records worktree directory that is not a registered worktree is refused with *ErrRecordsWorktreeNotPair.` (2) After `// a pair nothing names gets the current prefix's name.`, add the three lines: `// A weft branch that is not live is refused with *ErrNotLive (Records true).` / `// A task branch that is neither local nor on origin is refused with *ErrNotLive too.` / `// Both match ErrPairNotLive, and both are refused before any mutation.` (3) After `// The adopted local task branch is never fetched or replaced from origin.`, add `// A records branch checked out in another records worktree is refused even when the task branch comes from origin.` (4) Before `// With opts.Anchor naming another directory, the forked weft's content and marker move there.`, add the four lines: `// With opts.Parent naming a pair of the hub, the warp branch forks from that pair's last commit.` / `// The weft branch forks from that pair's records branch, and the origin record names the parent's branch and slug.` / `// Add does not check the tracked dirt of either worktree,` / `// and a parent that cannot be forked from is refused before any mutation.` Keep every other cut of that comment. Each named type exists in package fabricengine (ErrBranchExists at add.go:112, the others in addadoptonly.go)."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:31
    summary: "The Size table's production after-figures for internal/fabricengine (34 976) and the Sum (53 920) are the counts at the cut commit 888337024; the diff's end state, after the two comment-wrapping commits, counts 34 983 and 53 927"
    fix: "In _lym/landing/summary.md, under `## Size`, change the `internal/fabricengine` row's production cell from `35 773 → 34 976` to `35 773 → 34 983`, and change the Sum row's production cell from `54 768 → 53 920` to `54 768 → 53 927`. Every other cell matches a fresh count of HEAD and is left as it is. The fresh count sums `git show <rev>:<file> | wc -l` over the .go files of each package, splitting `_test.go` files from the rest."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/mergesiblings_integration_test.go:151
    summary: "The PushWeftUnaffected subtest and the file and test doc lines that cite it still assert that PushWeft is unaffected by a live merge record; PushWeft now lives in export_test.go as a test-only helper, so the subtest pins no production behaviour"
    fix: "In internal/fabricengine/mergesiblings_integration_test.go, delete the `t.Run(\"PushWeftUnaffected\", ...)` subtest of TestMergeSiblings_Dispositions. Change the file header line `// PushWeft and the read-only verbs stay unaffected.` to `// The read-only verbs stay unaffected.`, and change the doc line `// PushWeft and every read-only verb succeed unaffected.` to `// Every read-only verb succeeds unaffected.` Removing the subtest drops an assertion of a test that exists at the review base, so the commit carries a `Loosened-Check:` trailer naming TestMergeSiblings_Dispositions/PushWeftUnaffected. Its cause is that PushWeft has no production code left, since it moved to export_test.go. Unverified: whether any production push verb's behaviour under a live merge record should take that row's place; no test of one was read."
---

### [MEDIUM] Add's doc comment loses the engine's error contract

**Location:** internal/fabricengine/add.go#Add

**Issue:** The cut commit trims `Add`'s doc comment along with the narration of core rules, and in doing so drops the lines that name the refusals `Add` returns. Those refusals are `ErrBranchExists`, `*ErrAdoptLocalCheckedOut` and `*ErrRecordsWorktreeNotPair`, and `*ErrNotLive`, which matches `ErrPairNotLive`; each is refused before any mutation. The trim also drops the `opts.Parent` fork contract.

These are the engine's public error types, not core rules. `internal/battencli/readoptstop.go` still matches them with `errors.As` and `errors.Is` (lines 30–33, 109 and 128–131), and `add.go:316-318` still builds them.

The parent's added entry licenses cutting "doc narration of core rules" only. `_lym/landing/summary.md` claims "Each symbol keeps its contract", which does not hold for `Add`. The other doc trims I read (`Commit`, `RecordPushFailure`, `FailedPushesOwedBy`, `pushClassified`, `TipsOnOrigin`, `Cleanup`, `Remove`, `doc.go`) restate rules the core owns, and the verb contract stays in the symbol's own doc. `Add` is the one trim that removes engine-owned API.

### [LOW] The change description's after-counts are the cut commit's, not the diff's end state

**Location:** _lym/landing/summary.md:31

**Issue:** I made a fresh count of the `.go` lines per package at base `31dc1eae`, at the cut commit `888337024` and at HEAD:

- `internal/fabricengine` production: 35 773 at base, 34 976 at the cut commit, 34 983 at HEAD.
- `internal/fabriccore`: 11 768 → 11 717 production and 9 321 → 9 311 test.
- `internal/fabriclayout` and `internal/fabriccli` are unchanged.
- Test lines for `internal/fabricengine` are 48 310 → 48 336.

The two comment-wrapping commits of the range add 7 production lines to `internal/fabricengine`. So the summary's `34 976` and its production Sum of `53 920` describe the cut commit, not the diff under review, which ends at 34 983 and 53 927. The before-counts, the other cells and the pre-restructure figures (40 442 and 65 368, from the board entry) all match.

### [LOW] A merge-record test still pins PushWeft, which is now test-only

**Location:** internal/fabricengine/mergesiblings_integration_test.go:151

**Issue:** `TestMergeSiblings_Dispositions` keeps its `PushWeftUnaffected` subtest (lines 151–155), and its file header (line 6) and doc (line 54) still list PushWeft among the verbs a live merge record leaves unaffected. `PushWeft` now lives in `internal/fabricengine/export_test.go` as a fixture the tests call. So the subtest checks a test helper rather than any verb a caller can reach, and its doc line describes a verb that no longer exists in production code.

## Rejected

- lens:code-scope F2 (PushWeft moved to `export_test.go` instead of being deleted): the parent's entry asks to delete dead production code. `PushWeft` is gone from every production file, `PATTERN-test-only-code` places a helper only tests call in `export_test.go`, and three fixture tests still use it, as the change description states. The deletion the record asks for is made.
- lens:code-tests 1 (no row pins `addLedgerCreatedStamps`'s `overwrite=false` branch): the condition is the deleted inline loop's own, moved unchanged. The diff adds no behaviour there, so this is no new coverage gap.
- lens:code-tests 2 (no row pins `readJunctionFacts`'s strict flag): each side keeps exactly the pre-change lenient or strict handling of a link it cannot resolve. The behaviour is unchanged and was not covered before either, so the diff adds nothing uncovered.
- lens:code-tests 3 (no direct tests of `OriginParentRunStatus`, `OriginBattenStatus` and `OriginRunRecordsFile`): the merged helpers keep each function's reads, order and error texts byte-for-byte, as the correctness lens traced. The diff adds no behaviour these functions lacked before.
- lens:code-tests 4 (no two-failure row for `keepingFirstError`): the semantics are those of the three inline copies it replaces. The lens itself names the behaviour unchanged.
- lens:code-affected-set F2 (`junctionnames_test.go` stays an internal-package test): `TestConfigDirs` in the same file already needed nothing unexported before this diff, so the package choice predates the change. The diff only removed a comment line that had gone stale.
