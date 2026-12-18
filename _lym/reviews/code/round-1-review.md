---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:45
    summary: The change description says the sync registration serves twelve anchored-push rows, but TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection holds thirteen.
    fix: "In _lym/landing/summary.md line 45, replace \"the twelve anchored-push rows\" with \"the anchored-push rows of `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`\". Drop the count rather than correcting it to thirteen, since a tally goes stale when a row is added."
    origin: handler
  - id: F2
    severity: NIT
    class: consistency
    location: internal/fabricengine/broadrig_test.go:2
    summary: The new file header says the rig copies each test's hub and pairs from a template, but many tests still add their pairs per test through addBroadPair, which this file still holds.
    fix: "In internal/fabricengine/broadrig_test.go line 2, replace \"It copies each test's hub and pairs from a hub template.\" with \"It copies each test's hub from a hub template and adds the pairs a template lacks.\""
    origin: handler
---

### [LOW] The change description gives the wrong count of anchored-push rows

**Location:** `_lym/landing/summary.md:45`

**Issue:** The summary says the sync registration serves "the sync tests and the twelve anchored-push rows".
The rows table of `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` (`internal/fabricengine/broadsync_test.go`, rows from line 343 to 656) holds thirteen rows, from `ReplaySetsAsideTheCommitOfARunOriginEnded` to `RecordsBranchWithAnotherAnchorOnOriginIsAnchorChange`.
The diff does not bear out the description's claim.

### [NIT] The rig's file header claims more than the rig does

**Location:** `internal/fabricengine/broadrig_test.go:2`

**Issue:** The header now says the rig "copies each test's hub and pairs from a hub template."
The same file still holds `addBroadPair`, `addBroadPairWith` and `addBroadMergeTask`.
Tests still add their pairs per test through `addBroadPair`, for example at `broadreconcile_test.go:95-97`, `broadhostmerge_linux_test.go:61`, `broadhostgitrequest_linux_test.go:295` and `broadflows_test.go:583`.
A reader picking a file by its header would think every pair comes from a template.

## Rejected

- lens:code-scope, LOW: D8 asks for one copy helper and the diff has two, `copyBroadShape` and `copyBroadRegistered`. Rejected. A shape copy can reach only `hubforge.CopyHub`, because `shapeRegistration` is unexported, and a registration copy can reach only `hubforge.CopyRegistered`. So one helper holding both calls still has two builder call sites, the same count as now. D8's purpose is that the count never rises, and that holds: 66 at the base, 65 at HEAD, and the cap is lowered to 65. Folding the two helpers would not change the count, so this is no defect.

## Notes on the focus entries

Every focus entry was driven:

- **Two-origin build and copy (D2 bound).** They start the same git commands as before. The two-origin branch of `buildTemplateIn` copies two bares and calls `cloneHub(..., false)`. `requireBoardAtUpstreamTip` reads `refs/heads/<branch>` and returns `HEAD`, so the fold still runs `push --force origin HEAD`. The `config --get branch.<b>.merge` read and the `HEAD:<ref>` refspec sit only on the one-repository branch.
- **Shape name.** The mark enters `Shape.name()`, so `CopyHub` and `SharedHub` refuse a one-repository shape through `shapeRegistration`, and `Shapes()` is unchanged.
- **Tier1 row.** The new row in `template_test.go` asserts:
  - one origin under the copy root, for the prime worktree, the prime records and the board;
  - a clean board against its upstream;
  - origin's `refs/heads/main` at the commit of the cached code bare, which is an independent value;
  - no file naming the template root.

  The two-origin row keeps every earlier assertion. Its tip check now reads the branch's merge ref, which equals `refs/heads/<branch>` on a two-origin board.
- **Moved fabricengine tests.** They keep their assertions, and every writing test takes its own copy. Each of the four registrations has at least two copiers. The second clone in `squashBoardFlow` and the one in `TestReadRunPulled` still come from `hubforge.CloneSecond` in their own test.
- **Builder cap.** `builderCallCap` falls from 66 to 65, matching a call-site count I took at the base (66) and at HEAD (65). Copies go through the two helpers, and the prefixed build goes through the widened `addBroadPairWith`.
- **pairteardown and landingshed.** pairteardown renames only slugs that are plain names; `TestRemoveBenchPairs` and `TestRemovalsOfAReviewPair` keep slugs that carry meaning. landingshed's row with other tracked files, and `TestFinalize_OverRealHub`, stay built per test.
- **Docs.** `doc.go`, the Hub fixtures section and the study's preamble and index entry agree with each other. They keep `status: open` and the `git-lookups-in-process` item, name `hubforge-onerepo-fabric-teardown` for the three packages, and name `batten-fabric-test-restructure`.
- **Change description.** It names both record parts and their packages. It gives the before and after tier 2 figures with host and measured time. For pairteardown, which misses its target, it gives census per-test figures: the measured fall of 668 is at least 625, half the target, and with the named 1,406 it reaches the 1,250 target. The figures I could read in `lym gate report` agree with the after run of 12:15:17 on `neve`. The one count that does not match the diff is F1.
