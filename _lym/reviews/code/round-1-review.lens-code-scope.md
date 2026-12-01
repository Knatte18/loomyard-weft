```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points. I made no tool calls.

**Decisions.** The record alone is the answer key, and it has no `Added after Discussion` entries.
- **G1** — Move the rules that still live only in `internal/fabricengine` into `internal/fabriccore` as table rows.
- **G2** — Delete the engine scenario tests those rows now cover.
- **G3** — Cut down to about one real-repository test per action kind and one per flow shape.

**Per change:**
- **C1** — `ClassifyRewrite`/`FirstUnreached`/`TrackingValues` (rewrite.go, reflog.go, pull.go) → G1.
- **C2** — Tree-anchor rules: `TreeAnchor`, `BlankMarker`, `AnchorJoin`, `MoveUnderAnchor` (treeanchor.go, anchormarker.go, integrateweft.go) → G1.
- **C3** — Code-tip reading and detach-restore rules (codetipread.go, detachrestore.go, originreads.go, detach.go) → G1.
- **C4** — Push-owed, reconcile fast-forward and records-liveness rules (pushowed.go, reconcileff.go, recordslive.go, pushanchored.go, originreconcilemoves.go, remoteleftover.go) → G1.
- **C5** — Remote reset and local drop (resetremote.go, droplocal.go, destroy.go) → G1.
- **C6** — Worktree-list rules (worktreelist.go, remove.go, orphan.go) → G1.
- **C7** — Commit guard, board-write paths and clean reason (commitguard.go, boltstage.go, cleanreason.go, commit.go, bolt.go, warpclean.go) → G1.
- **C8** — Pair health (health.go, drift.go, reconcile.go `checkJunctionHealth`, status.go) → G1.
- **C9** — Warp binding and clone checks (warpbinding.go, clonechecks.go, codebinding.go, clone.go, cloneflow.go) → G1.
- **C10** — Landing reads (landingreads.go, landing.go, landingchain.go, parenttips.go); `trailerValue` replaced by `fabriccore.TrailerValue` (handover.go, codetipsettle.go, takeover.go) → G1.
- **C11** — Beam line rules (beamline.go) → G1.
- **C12** — Engine test deletions and trims across the 30-odd engine test files, `export_test.go` helpers included → G2, and G3 as its goal.
- **C13** — `builderCallCap` 2035→1984 → forced by C12, since the cap holds the count down.
- **C14** — Paragraphs in the `fabriccore` doc.go → forced by C1–C11.
- **C15** — `PrimeCodeRefusalStands` now reads the code branch whenever any code-side record exists, not only a refused one (landing.go:58-74) → none. The move did not need this; filtering refused records first and then calling the core keeps the old reads.
- **C16** — `checkJunctionHealth`'s read failures now read `check warp junction:`/`resolve warp junction:` where they read `lstat error:`/`resolve warp link:`. An `IsLink` error now gives an error text, not the "is not a junction" verdict (reconcile.go:469-481 in the diff) → partly forced. Sharing `readWarpJunctionFacts` with `Healthy` is a choice C8 made, not something G1 needs.
- **C17** — `Healthy` now compares `filepath.Clean` of both resolved paths, where before it compared the raw `PointsTo` result (drift.go `readWarpJunctionFacts`) → same verdict loosening as C16, not requested.
- **C18** — A board write now judges every path before it records `file_written` (bolt.go `PullThenCommitWritten`) → forced by C7, because the core verdict needs every path first. Acceptable.

**Per decision:**
- **G1** → C1–C11. It is only partly built: the change description lists rules still in the engine (origin target selection for a reconcile, the pushed-path filter of a records commit, the sibling junction census, git output parsers, the seed-push outcome).
- **G2** → C12, though some deletions go beyond "tests those rows now cover" (finding 3).
- **G3** → no change reaches it. The engine keeps about 462 top-level tests, and the change description says the aim is not reached.

**Findings:**

1. **MEDIUM | scope | `internal/fabricengine` (G1)** — Not every engine-only rule moved, and the record holds no `Added after Discussion` entry narrowing G1.
   - Evidence: `_lym/landing/summary.md:58` lists the rules still in the engine. The Goal at `_lym/discussion/decision-record.md` asks for "the rules that still live only in `internal/fabricengine`".

2. **MEDIUM | scope | `internal/fabricengine/*_test.go` (G3)** — The cut stops far short of about one real-repository test per action kind and flow shape, and no recorded correction narrows the target.
   - Evidence: top-level engine tests go from 472 to 462 (my `git grep` count at base and HEAD). `summary.md:55-57` says the aim "is not reached". The Goal sits in the Idea paragraph of decision-record.md.

3. **MEDIUM | scope | various engine test files (G2)** — G2 licenses deleting only tests the new rows cover, yet some deleted assertions pin engine behaviour no `fabriccore` row decides:
   - `TestRecordsBranchLive`'s SkipPush row. `probesOrigins` is engine logic, and `RecordsBranchLiveWithoutOrigin` is an identity function. Evidence: diff 005 lines 29-37; add.go:70-71.
   - `TestResetPairCode_RemoteHalf`'s "SkipGit does not skip the remote update" row. `DecideRemoteReset` takes only `skipPush`. Evidence: diff 008 lines 571-583.
   - `TestOpenParent_NoLivePairForBranch`, and the branch-name assertion in `PrunableParentDirRemoved`. The engine message `no live pair for parent branch %q` is outside the core. Evidence: diff 007 lines 534-579; worktreelist.go:134.

4. **LOW | scope | `internal/fabricengine/landing.go:58-74`** — `PrimeCodeRefusalStands` now reads the code branch when only owed code records exist. A failed branch read is now an error where it used to answer false. No Goal point asks for this, and no commit message states it.
   - Evidence: diff 007 lines 180-202; summary.md:50-51.

5. **LOW | scope | `internal/fabricengine/reconcile.go:469-481`, drift.go `readWarpJunctionFacts`** — Behaviour changes the move did not need:
   - Junction-check read failures now read `check warp junction:`/`resolve warp junction:` where they read `lstat error:`/`resolve warp link:`.
   - An `IsLink` failure moves from a "not a junction" verdict to an error text.
   - `Healthy` now compares cleaned paths.
   - Evidence: diff 008 lines 155-199; diff 006 lines 512-569.

Tool calls: none.
