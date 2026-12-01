---
verdict: BLOCKING
findings:
  - id: F18
    severity: BLOCKING
    class: design
    location: _lym/plan/11-remeasure-doc.md:13
    summary: "Card 11's `lym gate test --wait --tier 1 --all` is carried by the gate's green record on an unchanged tree, so the second run of a side runs no test and the medians D10 asks for are not of real runs"
    fix: "In card 11's Intent, write the measuring command as `lym gate test --wait --tier 1 --all --no-carry` and say it is used for every run on both sides, the run that writes the git trace2 files included. State the reason in one line: `lym gate test` carries a passing tier forward over an unchanged tree, manual calls included (internal/gatecli/doc.go, section `Green record`), so without the flag a repeated run runs no command, and a first run on this branch's tree can skip packages an earlier gate recorded green. `--no-carry` exists (internal/gatecli/cli.go:142)."
  - id: F19
    severity: MEDIUM
    class: consistency
    location: _lym/plan/04-anchor-change-flow.md:95
    carries: F4
    summary: "Card 4 strips from refusal rows the one assertion that tells an engine branch's refusal from the refusal that follows it, and drops the empty-marker row, so removing any of those branches leaves TestAnchorChange green"
    fix: "In card 4's Intent: (1) the reserved-segment row keeps asserting `reserves`, since `.scratch` is also a link in the pair's code checkout and untracked, so anchortarget.go:51-58 and requireTrackedAnchorDir refuse it without the reserved list; (2) the restore-failure re-run keeps asserting `by hand`, since without AnchorRecoveryRefusal the move of `.lym` back onto the non-empty `.lym` fails anyway (anchorchange.go:286-296); (3) the empty own marker row stays, asserting `is empty`, and the sentence that drops it goes: it is the one test that BeginAnchorChange calls refuseEmptyOwnMarker (anchorchange.go:102), and without that call refuseUnsettledMoveSource refuses the truncated marker in other words; (4) the held lock of a live change keeps asserting `in progress in process <pid>` and the held lock of a dead process keeps asserting `is starting in another process`, since only these tell the two arms of heldMoveRefusal apart (anchorchange.go:159-165), and the sentence saying the held-lock rows assert no wording goes. The no-record held-lock row and the killed-record row stay as the card has them. Update the ImpactSummary to match. Unverified: that each row fails once its branch is removed, since nothing was run."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
    answer: "Every row is now named and each branch is reached, but several rows no longer assert anything that fails when the branch goes; F19 carries it."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
---

### [BLOCKING] The remeasure command does not run the tests a second time

**Location:** `_lym/plan/11-remeasure-doc.md:13`

**Issue:** The card asks for at least two whole tier1 runs per side through `lym gate test --wait --tier 1 --all`.
The gate records a passing tier and carries it over an unchanged tree, for a manual call as for a gate key.
A tier with nothing left "takes no slot, runs no command" (`internal/gatecli/doc.go`, "Green record").
The hub's `tier1` declares no `carry: false`, so the second run on either side measures nothing.
The line is new in this round's fix of F9.

### [MEDIUM] Kept anchor-change rows no longer pin the branch they are kept for

**Location:** `_lym/plan/04-anchor-change-flow.md:95`

**Issue:** The card keeps rows because "their branch stays an engine read or comparison", then drops their wording.
For the reserved segment and the restore-failure re-run, a second refusal follows when the branch is removed,
so the bare "refusal and unchanged weft" assertion still passes.
The two held-lock rows with a record become identical assertions.
The dropped empty-marker row is not wording-only: it reaches a call in `BeginAnchorChange` that no other test reaches.

## Focus verdicts

- Card 8's one-repository and drop-local claims: every test and subtest has a cut with a successor or a stated rule.
  No defect to file.
- Engine branches after rules move to the core: the trailer, drop-local and records-layout paths keep a reaching test.
  Anchor change does not (F19), and the further gaps are listed under Rejected.
- Card 4's lock and upstream failures: the card's text keeps the rollback, record removal and return values.
  The failed upstream read after the unwire has a core row only.
- Card 11's commands: they do not measure as written (F18).
- Card 2 against `commit.go`: the stated returns, records and pushes match. No defect.
- Cards 1 and 6: `TrailerCommits` has one body, card 1's. No defect.

## Rejected

Defects seen but not filed, because an incremental round takes a new finding only at BLOCKING on a changed hunk.
None of them was judged wrong; the first two are the most serious.

- Card 6 deletes the history row of `TestCommittedAnchoredFile` as held by `TestAnchoredFileFirstParentHistory`.
  That is false: the row is the one test of `CommittedAnchoredFileHistory`, which the other test never calls,
  and `internal/loomcli/projectrecord.go:112` uses it in production.
- Card 6 puts the set-aside mutation assertion in `TestRemove_Snapshot`, which tests `Remove`'s snapshot.
  `Remove` records no `tag_created` there, so the assertion cannot pass.
  `TestSnapshotUncommitted` already asserts one `commit_created` and one `tag_created`.
- Card 6 also drops "ordering assertions" that `TestSlugRecordsTags` does not have.
  Its single `AnchoredFileAt` row cannot cover both the found and the absent-path answers.
- Card 2 deletes `TestCommit_DotLymPath_HardErrorsAndCommitsNothing`.
  I found no other engine test that a `.lym` path reaches `Commit`'s never-committed refusal, and the core row sets the fact itself.
- Card 2's `CommitWeftForTest` composes the message and records the correspondence itself,
  so the unborn-warp tests built on it would assert the helper's decision and not `Commit`'s.
- Card 3 drops `TestTreeAnchor`'s fallback row, though the fallback return stays in `treeAnchor`.
  It also deletes `TestMoveInProgress`, the one test I found of `MoveInProgress`'s answers under a held lock.
- Card 4 names no field or phase for the `.lym` presence reads today's code makes mid-flow,
  in `rollback` and after an integration (D3); `runRule` starts from an empty snapshot.
- Card 4 says a test cannot fail the weft write lock on a real hub.
  `weft.write.lock` is its own file, so a directory at that path should fail the open (not run),
  which would make the `weftLockFail` seam unneeded.
- Card 2's seam test uses two plain repositories, while the acceptance criterion asks for a real hub.
- The part's fabric test code looks set to grow, against the parent's added entry:
  seven new core tables and the guards outweigh the deleted files and rows. This is an estimate, not a count.
- Card 5's `WeftProbeVerdict` returns a `next Field` with no field constant listed, and types its verdict as the facts.
- Card 10 leaves the `Rule:` line of `PATTERN-fabric-boundary.md`'s "Fabric isolation" section without `shed`.
- Card 9 puts import-graph helpers only one package uses into `scankit`.
  The `PATTERN-test-only-code` entry line admits a kit, while its background sends one-package helpers to a `_test.go` file.
