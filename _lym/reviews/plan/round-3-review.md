---
verdict: BLOCKING
findings:
  - id: F17
    severity: BLOCKING
    class: scope
    location: "_lym/plan/00-overview.md#Card Index"
    summary: "No card carries the amending entry 'The change must cut test code: second deletion cards for landingshed, pairteardown, fabriccli and gitrepo': the Card Index ends at card 24, so none of the four deletion cards or the closing measure card exists, and the touched packages hold 63520 test lines against 59900 in the Before table."
    fix: "Insert five cards after card 24 with `lym loom insert-card` at positions 25 to 29: second cuts of landingshed, pairteardown, fabriccli and gitrepo, then a second measure card. Chain them by After: card 25 on 24-measure-after, each later one on the one before. (A) Each cut card's Intent restates the entry's rules (1) to (5) as its keep rule, replacing the one in cards 20 to 23 and the decision record's D4, D7 and card-21 entry, and says no test is deleted before its real outcome checks stand in an existing row or flow step. No redundancy run, no production behaviour change. (B) Each cut card states a line floor, since the frozen overview cannot take one. Bar: the six packages plus landingcore go from 63520 lines to at most 59899, a cut of at least 3621. Proposed floors: gitrepo 2000 (from 10012), landingshed 900 (from 16413), pairteardown 700 (from 7085), fabriccli 500 (from 7681), 4100 together. Candidates the figures file keeps under the old rule, sized by line span but not read check by check, so their net saving is unverified: gitrepo TestMergePrimitives (merge_integration_test.go:56, 578), TestHistoryReads (blobread_integration_test.go:43, 380), TestGitReads (gitreads_integration_test.go:21, 360), TestCommitAndReadPrimitives (gitrepo_test.go:126, 354), TestReportReads (reportreads_integration_test.go:72, 262); landingshed TestFinalize_StuckReasons (finalize_test.go:593, 269), TestFinalize_OwnerChecks (finalize_owner_test.go:25, 253), TestFinalize_ConfigChangeNotice (finalize_test.go:901, 218); pairteardown TestReadRun (runread_test.go:118, 385), TestTeardown_OriginSeams (originseams_test.go:40, 247); fabriccli TestCommand_CleanupRemoveScenario (cleanupremove_integration_test.go:106, 431), TestCommand_CloneFlow (cli_test.go:73, 385), TestCommand_PushAndSyncFlow (pushsyncstatus_integration_test.go:44, 368). (C) Name what stays: the standing fakes of D4 for GitHub and LLM sessions; the D6 keeps (gitrepo parity_test.go and gogit_test.go, fabriccli requiredseams_integration_test.go, pairteardown's tier2 test); the guard and source-scan tests of D7. The gitrepo card also keeps TestPush, TestPush_AFailedRecordAfterALandedTransferStillSucceeds, TestOwnBranchPlumbing, the newBareRemote, newRepoWithRemote and cloneFromBare bindings and branchSHA, because 7fb00112a is still not an ancestor of HEAD and rewrites those tests (overview decision on its push tracking writes). (D) Name the checks that move before their test goes, else the test stays with its reason: TestEndBeforeSessionDown's refusal of a running unpaused run and spared dobby; TestRemovePair_ClearStray's stray deletion; in landingshed the rules of autorun_test.go, TestParentMergeTip and finalize_landingrecord_test.go, which no landingcore row holds. (E) Each cut card lowers its package's builderCallCap to the new count itself, since scankit.RequireFixtureBuilderCap passes any count below the cap. It updates the package's doc.go, its figures-file Deleted tests part, and every place naming a test it deletes, found by a repository search the Intent names: docs/research/no-fake-other-modules/loom-landing.md (rows 142 to 144 and the landingshed section), fabric-batten.md (rows 29 and 30), pattern/PATTERN-run-fsm.md, PATTERN-single-repo-hub.md, PATTERN-gitrepo-client-boundary.md, PATTERN-tent-git-writes.md, PATTERN-tent-exits.md, and test names in Go comments such as internal/pairteardown/followup.go:21; list the files it edits as targets. A card that widens a tier0 table states the seconds added. (F) The measure card re-measures by card 1's rules (lines, top-level tests, tier1 git calls from --no-carry calls), rewrites the After figures of docs/benchmarks/test-cut-landing-fabric.md with its date and host, names any baseline rise, and states the total test lines of the touched packages, landingcore included, against the Before total of 59900."
prior:
  - id: F15
    status: resolved
  - id: F16
    status: resolved
---

# Plan review, round 3

The amending entry of 2026-12-22 is carried by no card.
Both findings of the previous round are resolved.

### [BLOCKING] The second deletion round has no cards

**Location:** `_lym/plan/00-overview.md`, Card Index

**Issue:** `_lym/loom/amendment.yaml` names the parent's entry of 2026-12-22,
which asks for four further deletion cards and a second measure card after card 24.
The Card Index ends at `24 — measure-after`, and HEAD is that card's commit.
Cards 20 to 23 are done and keep a test whenever a row or flow lacks one of its checks, which is the rule the entry replaces.
The figures file's After table totals 63520 test lines against 59900 before, so the entry's proof fails on the current tree.
My `grep -c` count of the four cut packages and `internal/landingcore` matches that table.

## Focus verdicts

The focus directive was written for cards that have since landed, so each question is judged against the current tree.
I ran no test this round.

- **Names reaching `internal/landingcore`:** not a defect.
  Its non-test files import only the standard library, and halt kinds, prefixes and key names arrive as fact fields.
- **Cards 23 and 17 against `7fb00112a`:** not a defect.
  `push_test.go` binds the three old builder names, and the `cloneFromBare` call in `TestOwnBranchPlumbing` is unchanged.
  The commit is not merged, and F17 keeps those tests out of the second cut.
- **Finalize's unmoved choices under D2:** not a defect today.
  `autorun_test.go`, `TestParentMergeTip` and `finalize_landingrecord_test.go` still exist and hold them.
  F17 carries the condition on deleting them.
- **Card 21 against D7:** not a defect today.
  `TestEndBeforeSessionDown` and `TestRemovePair_ClearStray` are kept, and F17 carries their checks forward.
- **Card 8's `newLandingDeps`:** not a defect.
  The figures file records that `internal/landingshed` passed its tier1 call after the flow landed.
- **Cards 2 and 15 against staged facts, and cards 4, 13, 14 and 22:** not a defect.
  `TestReadRun`, `TestRemover`'s remaining rows and `TestChangeAnchor`'s remaining rows are kept,
  and `coversGate` is set from `landingcore.RerunProbeCovers` in `internal/landingshed/verifygate.go`.
