---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:7
    summary: The change acts on the test-time-remeasure study but leaves its preamble and index entry saying nothing has acted on it, against PATTERN-research-preamble.
    fix: "In docs/research/speed/test-time-remeasure-2026-12-06/report.md, keep `status: open` and replace the preamble's `outcome` text \"open; nothing has yet acted on the study.\" with one that opens with `open;` and names what this change did to `internal/beamcli`, for example \"open; `internal/beamcli`'s tier1 serial phase was cut by running four of its serial tests in parallel, without the rewrite the study proposes; the other ranked packages are not yet acted on.\" Word it to match what the final diff does once F2 is settled. Put the same outcome text on the index entry's `Outcome:` line at docs/research/README.md:453. Change no other line of the report."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/beamcli/dobbydeps_integration_test.go:675
    summary: "The Goal's \"few broad tests over one shared rig\" is not built: every tier1 test still builds its own hub, and the diff swaps two per-test rigs for other per-test rigs."
    fix: "Fold the tests that each build their own `landingHub` rig into one broad parallel test that calls `landingHub(t)` once and runs each former test as a `t.Run` subtest over that rig: TestHubDobbyDeps_LandsOnlyAFlaggedBeam (dobbydeps_integration_test.go:728), TestHubLandDeps_MarkReadyCommitsAnUncommittedFlaggedRecord (:767), TestHubLandDeps_FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig (:800), TestHubDobbyDeps_PullRequestRecordedReadsTheBeamLandingRecord (:887), TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick (:995) and TestHubDobbyDeps_LandNoticeReadsTheRunsWorktreeLayer (:1030). Do the same for the two `orchMailHub` tests, TestHubDobbyDeps_RunNoticePostCarriesTheRunsAutonomy and TestHubDobbyDeps_RunListingPostsARefusedAutonomy (dobbynoticestamp_integration_test.go:123, :238). Keep every assertion. Unverified: that each former test's writes, such as a land, a ready mark, a filed task or posted mails, leave the shared rig in a state the next subtest's assertions accept; order the subtests so they do, or keep a test on a rig of its own where they cannot, and say which in the change description. Re-measure tier1 twice on the final commit and replace the summary's final rows."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Design decisions
    summary: "The Goal's \"move the package's decisions into code that does no I/O and test them as table rows at tier0\" is not built; the summary waives it on the writer's own claim that most decisions already sit behind tier0 seams, with no record entry backing the waiver."
    fix: "The parent rules between two choices. Accept the waiver: the code stays as it is, and the summary's 'The tier0 layer was left as it is' bullet stands as the stated reason. Or build it: the fixer names each decision the remaining tier1 tests drive that no tier0 table row covers, moves it into an I/O-free function in internal/beamcli and adds it as rows to that package's tier0 table test. Unverified: which decisions those are, since the summary says only 'most' are covered and names none outside."
---

### [BLOCKING] The acted-on study's preamble and index entry are left unchanged

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:7`, with its index entry at `docs/research/README.md:453`

**Issue:** The Goal cites this report's section "Packages worth a fabricengine-style rewrite" as the reason for the task, and the diff acts on it for `internal/beamcli`.
`pattern/PATTERN-research-preamble.md` requires a change that acts on a study to update the report's preamble and its index entry in the same change.
Both still read "open; nothing has yet acted on the study." (`report.md:7-9`, `README.md:453`).
A listed constraint's violation is BLOCKING.

### [BLOCKING] No shared rig: the tier1 tests still build one hub each

**Location:** `internal/beamcli/dobbydeps_integration_test.go:675`

**Issue:** The Goal's How asks for few broad tests over one shared rig, as the `internal/fabricengine` rewrite did.
At HEAD the package still has 42 tier1 tests in 16 files and 38 `hubforge.CopyHub` calls.
Six tests each build their own `landingHub` rig and two each build their own `orchMailHub` rig.
The diff's rig change (`dobbydeps_integration_test.go:846`, `:862`) swaps `landingHub` for a plain `CopyHub` in two places, which is a cheaper rig per test, not a shared one.
The summary's design decisions do not mention this point.
The Aim's 10 s tier1 target is met in one of the two final runs (go test 5.5 s and 16.6 s), so the four parallelism and sleep changes alone leave the Goal partly met.

### [MEDIUM] The tier0 move is waived without a recorded ruling

**Location:** `_lym/landing/summary.md`, section "Design decisions"

**Issue:** The Goal's first How point asks to move the package's decisions into I/O-free code tested as tier0 table rows.
No change in the diff does so.
The summary says "Most of the package's decisions already sit behind seams that its 290 tier0 cases test as table rows", which concedes that some do not, and the record holds no `Added after Discussion` entry that waives the point.
Whether that claim holds and the point may be dropped is the parent's ruling, so this is class `decision`.

## Rejected

- code-scope finding 3 (the Aim is met only partly): the same gap as F2, whose issue now carries the partial-target evidence.
- code-correctness, code-tests: both lenses reported no finding.
  I checked the same paths: `stepAutonomy` with a nil env inherits the process environment, so the production child keeps its old directory and environment.
  The three strand-name tests share no process-global state once `TestMain` unsets the variable.
  The two plain-copy tests still drive `wireDobby` and `CodeReviewCaps` over a hub base with the old keys, which is the path they pinned.
  The re-exec poll is bounded by `reexecDeadline`.
  No assertion was widened or removed, so no `Loosened-Check:` trailer is needed.
