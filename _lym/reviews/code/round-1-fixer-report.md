---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The checkout of d87a9ce24 at /home/knatte/Code/remeasure-d87a9ce24 existed when the round started and was gone when the measurement came due, and this session creates no worktree. Applied the fix's fallback: the doc no longer calls 67f6a9c60 final and names the later commits its times, fixtures and gate scope leave out. The test lines and their line in the brief are recounted from git. Times, runs, receiving packages, fixtures, gate scope and the machine block still describe 67f6a9c60."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "After F9 the rollback reads NewLymErr, not LymErr. The rollback row wanting the backward .lym move sets NewLymErr, and a further row with LymErr alone wants no backward move. The apply-rule row is as proposed."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`e8a4a47df`): the anchor content move's rules are in `internal/fabriccore/anchormove.go`, with tier0 rows in `anchormove_test.go` and both `doc.go` files naming them.
  Order of reads, messages, plain errors, mutation entries, seams and the `moveWeftContent` signature are unchanged.
- **F2** (`61bf8ee9b`): an undo step no longer sets the cause. New engine test over a standing integration record with an empty tip and no upstream, with a clean and a failing undo.
  Read before applying: the existing seams cannot fail an undo step on this path, so the test holds `index.lock` and plants a stray file, which fails the restore.
- **F7** (`61bf8ee9b`): rows for the failed looks.
- **F9** (`61bf8ee9b`): new fact `NewLymErr`; `AnchorRollback` and the backward move read it alone.
  No engine test provokes a failed look under the old anchor only, so the engine's filling of the fact is held by no test.
- **F5** (`c9d515122`): both kept rows assert which message was chosen, with a `Loosened-Check` trailer for the rows left removed.
- **F6** (`9cb1c73ef`): the fallback row and the absent-path assertion are back.
- **F8** (`f06829162`): comment rows and wording.
- **F4** (`6a1a9781b`, trailers completed in `ba04bd614`): redundant tests cut across the five packages.
  Fabric's test lines are 66,354 at the end of the round, against 67,031 at `7b93b045b` and 67,635 before the round: 677 below the part's base, about 1 percent.
  The cut is smaller than a reader might expect from "clear": three searches found no larger set of deletions with a named holder or a small stated loss.
  The trailers give the line counts as their measured cause; they measure why the cut was made, not each removed check.
  The `--warp-path` row named in one trailer was restored in `1814691fc`.
- **F3** (`5ed82411c`, recounted in `7f7b54961`): see the disposition.
- **Self-check fixes** (`1814691fc`).
- **Gate repair** (`61a919c1a`): the gate found comment lines this round added that wrapped mid-sentence, two in `internal/fabriccore/anchormove.go` and one in `internal/fabriccore/doc.go`.
  Each is now one sentence per line.
  The change is comments only.

The fabric packages' tier0 and tier1 tests passed after the last change to behaviour or tests (3,803 passed, 1 skipped in tier1).
After the gate repair, tier0 of `internal/fabriccore` and `internal/testkit` passed.
Tier2 was not run.

- **Second gate failure** (`436105cfc`): `TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity` of `internal/gatecli` failed once, its tier6 run staying on this machine.
  The round touched no farm code.
  The test passed 3 of 3 alone, and the whole `internal/gatecli` tier1 passed (945 passed, 1 skipped).
  The cause was not established then, since the test discarded the call's output; the change added that output to the failure message.
- **Third gate failure** (`82ea4a84d`): the same test failed again, and its output read `no farm is connected to the farm listener`.
  The subtest declared tier6, rewriting the gate config while a farm was connected.
  A temporary probe, since removed, showed that an empty gate config reads as `gate.farm.enabled is false` and drains the listener.
  That the listener read the file mid-rewrite in the failing runs is an inference: the failure was not reproduced alone, in 15 runs.
  The test now declares tier6 before the farm connects.
  After it, `internal/gatecli` passed in tier1 (945 passed, 1 skipped), and in tier0 with `internal/testkit`.
  One local run of the whole of tier1 during the investigation ended with the memory guard killing `gatecli.test` (4980 MB against 4096 MB); not investigated.
`_lym/landing/summary.md` does not exist, so the change description was not edited; the deleted and kept tests are listed in the F4 commit messages.

### Red-checks

Each was broken in the working tree, seen to fail through the gate, and restored.

- `TestAnchorMoveRules`, every row and assertion: the name filter, the step rule, the destination refusal both ways, the commit paths and the message broken in two runs.
- `TestAnchorChange` upstream-less re-run: "An undo step fails too" failed against the unfixed code with the restore error as cause; "The undo is clean" failed with the missing-upstream cause dropped.
- `TestAnchorChangeFlow`: `ALandedRerunListsTheMoveToReportAFailedLook` failed with the `LymErr` clause removed; the three `Rollback` rows failed with the rollback condition reading `NewLym` alone, reading `LymErr`, and always true.
- `TestOriginNamespaceAt`: both rows failed with `originMissing` inverted.
- `TestTreeAnchor/NoWiredNameAnswersTheFallback`: failed with the fallback return emptied.
- `TestCommittedAnchoredFile`: the absent-path assertion's test failed with the not-found branch disabled.
- `TestCommand_RefusesBeforeAnyHubWork/WarpPathWithNonPushVerb`: failed with the warp-path half of the check removed.
- `TestBuilder`: failed with the anchors map shared.
- `TestCommand_WeftSiblingNonAnchoredCwdGetsTheWeftRefusal`: failed with the refusal's wording changed.

## Self-check

- fix-code-correctness, LOW, pull subtest name says either side: fixed.
- fix-code-correctness and fix-affected-set, LOW, `TestCommand_CleanupRemoveScenario` comment still names remove: fixed.
- fix-code-correctness and fix-affected-set, LOW, `destructivegaps_integration_test.go` header names an unused helper: fixed.
- fix-code-correctness, LOW, over-long comment in `anchorchange.go`: fixed.
- fix-code-correctness, LOW, new subtest without `t.Parallel`: fixed.
- fix-proposal (MEDIUM) and fix-consistency (LOW), `TestCloneHub_AnchorAdoptPath` comment names a removed clone: fixed.
- fix-consistency, LOW, `hubmutation_integration_test.go` header names the vanished pair: fixed.
- fix-consistency, LOW, `TestOneRepositorySecondMachine_AdoptPullAndReplay` comment names the records push: fixed.
- fix-consistency, LOW, `anchorchange_integration_test.go` header says every refusal: fixed.
- fix-proposal, LOW, the `--warp-path` refusal row was the only cover of that half of the check: fixed, row restored.

## Disputed

None.

## Deferred

- F3, the re-measurement of times, fixtures, gate scope and receiving packages (D10).
  It needs a checkout of `d87a9ce24` provided to the session, both sides measured in one session on the final tree.
  Until then the doc's 35 percent verdict describes `67f6a9c60`.
- The farm listener draining on a config file read mid-write: unfixed outside the test.
  `configengine.Set` rewrites the file in place, so any config write can drain a live listener.
  The change belongs to the farm and config code, outside this task; the parent was told.

## Rulings

None.
