---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/pusherreads_integration_test.go#TestTipsOnOrigin
    summary: The deletions removed engine behaviour no core row asserts, with no Loosened-Check trailer. Lost are the TipsOnOrigin git read, the kept HeadContains answer, the pair-folder namer seam, and the typed errors ErrNotLive and ErrNoSurvivingAnchor.
    fix: "Restore from the review base 93abeda3 (git show 93abeda3:<path>) these tests and the helpers they need. (1) TestTipsOnOrigin in internal/fabricengine/pusherreads_integration_test.go, the one test of TipsOnOrigin and of readLocalBranch's askHeld branch (pusherreads.go:90). (2) TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory in internal/fabricengine/codetip_integration_test.go, then put back the codetip header sentence naming the answers HeadContains keeps. (3) The NamesHubFileFoldersByTheInstalledNamer subtest of TestRegenerateHubWorkspace in internal/fabricengine/hubworkspace_integration_test.go, run before the parallel subtests, with the header lines naming the namer's process-global state. (4) One assertion that Add returns *ErrNotLive matching ErrPairNotLive: the 'a weft an archive tag covers' row of TestAdd_AdoptOnly in add_adoptonly_integration_test.go, with requireNotLive, or that row alone as a plain subtest. (5) TestPull_NoSurvivingAnchorAborts in pull_integration_test.go, giving buildReconcileFixture back its initWarpSHA return and updating every caller (parenttips, pull, worktreeseam). Then set builderCallCap in internal/fabricengine/builderbudget_test.go to the count TestEngineTests_StayWithinTheBuilderCallCap reports, and update the before/after figures and the deleted-test examples in _lym/landing/summary.md. Unverified: that each restored test still fails once the engine code it covers is broken."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-single-repo-hub.md:15
    summary: The rule document still names the deleted TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout as a holder of the prime records branch rule over both layouts.
    fix: "In pattern/PATTERN-single-repo-hub.md line 15, replace `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout` with `fabriccore`'s `TestPrimaryWeftBranch`, whose rows at internal/fabriccore/cleanup_test.go:17-33 cover the one-repository and two-repository layouts. The line then reads that `TestPrimaryWeftBranch` and `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable` hold it over both layouts."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:32
    summary: The board entry's Idea asks to keep about one real-repository test per action kind and one per flow shape. The diff removes 29 of 499 top-level tests and the change description says the cut falls far short of that shape.
    fix: Leave the code as it is and defer to the run's parent. The parent either accepts the partial collapse as closing this task, or files a board note for a new task that first moves the rules with no core row into internal/fabriccore and then deletes their engine tests.
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/doc.go:750
    summary: doc.go states the real-repository tests here are one per action kind and one per flow shape, and the builderbudget_test.go header says the same. The tree does not hold that shape.
    fix: "In internal/fabricengine/doc.go, replace the line `// The real-repository tests here are one per action kind and one per flow shape.` with `// A real-repository test here pins a git effect, a flow, a guard, a lock or an interleaving, never a rule a core row decides.` In internal/fabricengine/builderbudget_test.go lines 1-2, replace the header's second line with `// so a new rule test goes to internal/fabriccore instead of building repositories here.`"
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/builderbudget_test.go:766
    summary: The cap test passes on a count of zero, so a mistyped builderPackages entry or a moved package leaves it passing while it checks nothing.
    fix: "In TestEngineTests_StayWithinTheBuilderCallCap, after the existing `scankit.RequireFloor(t, scanned, 1, ...)` line, add `scankit.RequireFloor(t, total, 1, \"fixture builder calls in internal/fabricengine's tests\")`. RequireFloor takes any int count (internal/testkit/scankit/scankit.go:285)."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:11
    summary: The change description says every table left with one case was flattened, but TestReconcile_RefusesEmptyAnchorMarkerInsteadOfWiringAtTheRoot and TestRefusedPushStands keep one-row tables.
    fix: "In _lym/landing/summary.md line 11, change the sentence to `Some tables or subtest groups left with one case were flattened into a plain test body.`"
---

### [BLOCKING] Deleted tests took engine behaviour no core row covers

**Location:** `internal/fabricengine/pusherreads_integration_test.go`, `codetip_integration_test.go`, `hubworkspace_integration_test.go`, `add_adoptonly_integration_test.go`, `pull_integration_test.go`

**Issue:** The deletion criterion was "a `fabriccore` row asserts the same decision". Five deleted tests pinned what the engine does around such a decision, and no core row asserts that part:
- `TipsOnOrigin` (`pusherreads.go:209`) now has no test anywhere, though `internal/battencli/wire.go:1868` and `internal/beamcli/dobbydeps.go:923` call it. Core `TestRunAhead` covers `TipsHeldOnOrigin`, but not the engine's tracking-ref read in the `askHeld` branch (`pusherreads.go:90`).
- No test fails now if the engine stops keeping its `HeadContains` answer (`warpforward.go:57-69`). Core `TestHeadAnswerKept` decides only whether a kept answer still holds.
- The one engine test of the pair-folder namer seam is gone. The board entry itself keeps one seam test per flow shape.
- No test makes `Add` return `*ErrNotLive`/`ErrPairNotLive`, which `internal/battencli/readoptstop.go:33` matches.
- No test makes `Pull` return `ErrNoSurvivingAnchor`.

The range carries no `Loosened-Check:` trailer, and the change description says such reads are kept.

### [MEDIUM] PATTERN-single-repo-hub names a deleted test

**Location:** `pattern/PATTERN-single-repo-hub.md:15`

**Issue:** The line still cites `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout`, which this diff deletes, as one of the two tests that hold the prime records branch rule over both layouts.

### [MEDIUM] The goal of one test per action kind and flow shape is not reached

**Location:** `_lym/landing/summary.md:32`

**Issue:** The change description is open about it: most of the package stays, because many rules have no core row yet. Whether that closes the task is the parent's call.

### [MEDIUM] doc.go and the cap test's header claim a shape the tree lacks

**Location:** `internal/fabricengine/doc.go:750`

**Issue:** Both sentences state as fact that the real-repository tests are one per action kind and flow shape. The change description says the cut is far smaller.

### [LOW] The cap test passes vacuously on a zero count

**Location:** `internal/fabricengine/builderbudget_test.go:766`

**Issue:** `RequireFloor` guards the number of files scanned, not the number of calls counted.

### [LOW] Change description overstates the flattening

**Location:** `_lym/landing/summary.md:11`

**Issue:** Two tests keep one-row tables.

## Rejected

- affected-set finding 4 (`doc.go:751` documents another package): the sentence tells this package's test writers where a rule test goes instead of here, which is this package's own test layout.
- correctness lens: it reported no findings. The tier0 run of the cap tests passed, with the counter covering `export_test.go` and resolving the root from `go.mod`.
