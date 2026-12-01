---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: scope
    location: internal/fabricengine/pull_integration_test.go:1
    summary: "The earlier part's net stays positive only on the review-range figure. Measured at HEAD, this diff is +65 -342, net -277 (git diff --numstat be3f23f2..HEAD). Against the landed commit 07b2df8e6 (+1879 -1717, net +162, git show --numstat over the three fabric packages' test files) the sum is -115, so the entry's goal holds. Against the part's review-range figure in the entry's Seen section (+324) it is +47, still above zero. The fixer checked the reconcile test files and the fabriccore tables test by test, and summary.md lists what each kept test alone pins. The open question is which figure the entry means, and whether the 48-line shortfall on the review-range figure is accepted. Only the parent can settle that."
    fix: "Two choices; the code is complete under the first. (a) Accept the landed commit's figure, which the entry's Seen section also quotes as that part's own net. Then the -115 sum meets the entry, no code changes, and this finding closes. (b) Hold to the review-range figure. Then cut at least 48 more net test lines from internal/fabricengine or internal/fabriccore by the entry's rule, and re-measure the table in _lym/landing/summary.md from git diff --numstat be3f23f2937c9c6a520a7242363def84a1a4407f..HEAD. Unverified: that 48 more duplicate lines exist. The fixer's check found none, and this review did not repeat that check test by test."
  - id: F2
    carries: F7
    severity: LOW
    class: consistency
    location: internal/fabricengine/codetipsettle_integration_test.go:76
    summary: "The pull refusal now names the records store's directory, so a pull naming the wrong directory fails the Pull row. But the cut still removes assertions that no other test holds, with no Loosened-Check trailer in the range. (1) The deleted TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails asserted the records branch left at its HEAD and WeftPulled false. The Pull row drops the result and asserts only the tracking refs. (2) The deleted origin marker-change subtest of TestPull_WeftDivergedWarpAdvancesCleanly asserted warp and weft HEAD unchanged and neither side reported moved. TestPull_UpstreamAnchorStopRunsInTheAnchoredDir (pull_integration_test.go:560) asserts only the error and the way forward. (3) The deleted seed-restore row of TestBolt_PullThenCommitWritten's diverged case asserted the skip, no write run, head at tip, a clean board and an empty record over a dropped seed. The named cover, TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict, drives PushRecorded, not PullThenCommitWritten. None of these three is named by a trailer; the trailers on d286bc53a and 1c112c8fa name the other removals."
    fix: "In TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs, after the tracking-refs check at codetipsettle_integration_test.go:74-76, add a check that every row leaves the records store's HEAD where it was. Use gitkit.RevParse(t, sibling, \"HEAD\") against before, which line 57 already sets, and use t.Errorf with a message in the file's style. Then commit with one Loosened-Check trailer for each removal still left unguarded. That is the pull refusal's WeftPulled false, the origin marker-change subtest's unchanged warp and weft heads, and the diverged Bolt pull's seed-restore row. Each trailer names the removed assertion and, as its cause, the measured test lines its removal saved, as the existing trailers do. Unverified: that the new HEAD check fails once a refused read moves the records branch. This review did not break the code to see it fail."
prior:
  - id: F1
    status: open
    answer: The fixer deferred it to the parent, and no added entry settles it. It is carried as F1 at MEDIUM, since on the landed commit's own figure the sum is -115.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: open
    answer: The directory is now asserted for every row, including Pull. Three removed assertions still have no trailer and no other holder, so it is carried as F2.
  - id: F8
    status: resolved
---

### [MEDIUM] The earlier part's net is negative on the landed commit's figure but not on the review-range figure

**Location:** `internal/fabricengine/pull_integration_test.go:1`

**Issue:** I re-measured both rows of the line-count table at HEAD, and they match `_lym/landing/summary.md`.
This change is +65 -342, net -277, and `07b2df8e6` is +1879 -1717, net +162, so together they come to -115.
The entry's Seen section gives the part's net as +324 over its review range and +162 in its own change description.
Its Idea asks for "that part's net" to turn negative.
On +162 it does.
On +324 it is +47.
The summary states both sums plainly, and it lists each reconcile test file and fabriccore table it checked, with what each kept test alone pins.
I spot-checked the summary's claims of cover:
`TestHealthy_ReasonCauses/NotAJunction`, `TestReadRecordedAnchor_MarkerSemantics`, `TestPullFlow`'s `NamespaceUnread`, `UpstreamStopAsksTheBranch` and `AnchorStopSkipsWarp` rows, the `HubVerdict_` rows, `BindingNoRecord`, and the prime's `up_to_date` side in `TestPullHub_StopsABoardSideAndAPairSideWithTheirDetail`.
Each exists and asserts what the summary says.
The removed prime and run-scope weft write lock rows go through the same `tryRecordsLocks` try-acquire as the kept pair row (`originreconcilemoves.go:64-98`).
The only thing they pinned beyond that row is which worktree each caller passes, and the summary lists that as given up.
The remaining question, which figure governs, is the parent's to rule on.

### [LOW] Three removed assertions still carry no Loosened-Check trailer and no other holder

**Location:** `internal/fabricengine/codetipsettle_integration_test.go:76`

**Issue:** The round-1 fix made the table's expected text name `git -C <records store>`.
A pull, or any of the other reads, that names the wrong directory now fails its row.
Three removals still fall under the loosened-check rule:
- The folded pull refusal lost its check that the records branch stays at `before`, and its check that `WeftPulled` is false.
  The `Pull` row discards the result (`codetipsettle_integration_test.go:45`).
- The origin marker-change subtest's unchanged-heads checks are gone.
  The anchored-directory test keeps only the error and the way forward (`pull_integration_test.go:582-591`).
  The sibling stops that still check unchanged heads are local stops: the empty own marker and the move record.
- The diverged Bolt pull's seed-restore row is gone.
  Its claimed cover goes through `PushRecorded` (`boltpullfirst_integration_test.go:716-739`), not `PullThenCommitWritten`.

`_lym/landing/summary.md` describes each of these removals, but the rubric asks for a trailer, and none of the range's trailers names them.

## Focus resolutions

- Net test-line growth: settled under F1.
  The table is accurate at HEAD.
  The review-range sum is +47, above zero, and the sum with the landed commit is -115.
  The summary records the test-by-test check of the reconcile files and the fabriccore tables.
- Replay that empties a commit: `TestRecordsReplay`'s first subtest (`replay_integration_test.go:96-117`) now replays a commit of `notes/up.md` with `up\n`.
  That is the same change origin's commit makes, so the commit empties only once replayed, and the subtest asserts it in `Dropped` beside the `--allow-empty` commit.
  It runs at the replay level and checks only that upstream sits under HEAD.
  No test at any tier drives `Pull` over a weft whose every local commit empties on origin's tip and checks `WeftPulled` with HEAD at that tip.
  The summary states this accurately at lines 28-30 and 118-119.
- Given-up lists: each guard the summary names exists and holds what it claims.
  The real-board seed-drop cover (`boltpullfirst_integration_test.go:354-379`) commits its seed on the stencil path while upstream moves `notes/up.md`, so the seed does not conflict.
  The summary says so at line 94, and it lists the lone conflicting seed as given up at line 110.
  The one gap is the trailers, under F2.
- Pull refusal: a pull naming the wrong records-store directory fails the `Pull` row (`codetipsettle_integration_test.go:56,71`).
  The removed records-HEAD and `WeftPulled` assertions carry no trailer, under F2.
- The header of `pull_integration_test.go` (lines 1-8) matches the tests that remain at HEAD.
