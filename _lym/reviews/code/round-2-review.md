---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The net shrink the fix asked for is there: -6 lines over all test files and testkit, -686 over fabricengine, fabriccore, fabriccli and testkit, and -54 with ideengine counted. The margin is small; see the prose."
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
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

Round 2, incremental, over `git diff 4dc99a25dc5d3e8dbaaab97f2df61598be5462c6..HEAD`.
All prior findings are resolved, and I found no new BLOCKING defect on a changed hunk.
I ran no test or build; the evidence is from reading the code and tests, searches, `git diff` and line counts.

The approval does not mean no gap is left.
The items under `## Rejected` are real and I verified them by reading, but this round's rules bar filing them.

## Answers to the focus questions

1. Test size: the fabric test code shrinks, by little.
   Net lines per package are fabricengine -2638, fabriccore +1616, fabriccli +198, testkit/fabrickit +138,
   ideengine +632, cmd/lym +47, beamcli +2 and boardengine -1.
   Test lines in the fabric packages and testkit go from 67717 to 67031.
   The added entry also lets review raise a part that barely shrinks.
   I did not keep F1 open on that ground, since the round 1 cuts already removed the only holder of some assertions
   (see below), and I found no named duplicate left to cut.
   Whether -54 with the moved tests counted is enough is a judgment the run's parent may want to make.
2. Removed or merged tests: not every removed assertion is still held; see `## Rejected`.
3. Late hub refusal in `createHub`: for a completed hub, a hub holding work and an unreadable hub,
   the refusal and way forward match the base's `existingHubError` text.
   No test drives this late path.
4. Supplied shortname: each of the three `validateShortname` call sites has a row that would fail without the check.
5. Records branch kept on rollback: `TestAddRollback_KeepsARecordsBranchThatStood` would fail,
   since `deleteBranch` runs `git branch -D`.
6. Typed errors: the `TestAdd_AdoptOnly` stop table reaches all three mappings through `Add`.

## Rejected

- Not filed, outside a changed hunk (card 2, `d1c673d79`):
  `TestRegenerateHubWorkspace/ListsFolderAddedWhileWaitingForTheLock` drove the production regeneration at the base.
  It now drives `HubWorkspaceFilesForTest`, which takes the lock and reads the layout in its own copy of that sequence.
  Production `regenerateHubWorkspace` could read the layout before locking and the test would still pass.
  `NamesHubFileFoldersByTheInstalledNamer` goes through the same copy,
  so dropping the `pairFolderNames` call from production would not fail it either.
  I found no other test that holds either behaviour, and no `Loosened-Check:` trailer names them.
  This is the most serious gap I found.
- Not filed, below BLOCKING: `357410ad6` removed `SkipsPairWhoseGitFileIsGarbage`.
  The remaining skip rows do not reach the `lymcwd.ResolveWorktree` error branch of `hubWorkspaceFolders`,
  so nothing holds that one broken pair never drops the others.
- Not filed, below BLOCKING: the same commit removed `LeavesOutBoltAndKeepsBoardAbsentWithoutABoard`.
  The core row `NoBoard` cannot hold the engine's read of whether the board directory exists,
  and my search found no test that regenerates without a board.
- Not filed, below BLOCKING: the same commit removed `ListsPairsWithAnUnusableParentRecordInTheHubFile`.
  I found no test that regenerates over an origin record that fails to parse,
  so the engine's setting of `pair.Unrecorded` is unheld.
  That flag is what keeps such a beam's workspace file from being removed as stale.
  Whether the removed test itself reached that branch is unverified.
- Not filed, below BLOCKING: the same commit removed `TestWireJunctions_RefusesRealWarpDirectory`,
  which `e7e73fad0` had named as the holder of a real directory's content surviving the refusal.
  The core junction rows hold the refusal and its text, not the content on disk.
- Not filed, below BLOCKING: the late refusal that F2 restored in `createHub` has no test,
  as the round 1 fixer report says.

## Focus departures

- "is each removed assertion still held, on the same behaviour and no looser, by a test that would fail if that
  behaviour broke?"
  I did not check every removed assertion.
  I listed the removed test functions and literal subtest names, read the commit trailers,
  and traced a selection in the add, hub workspace, junction, reset and regeneration tests.
  The unwire, scratch link, pair-branch and single-repository clone removals were not traced one by one.
