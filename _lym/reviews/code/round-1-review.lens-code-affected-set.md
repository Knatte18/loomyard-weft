```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, output, message or shape the diff changes, I found what calls, reads, asserts or documents it, and checked whether the diff left any of those wrong.

**Per change, the set found, covered or not**

1. **fabriccore signatures** (`UnsettledMoveSource`, `AnchorMoveSource.Staged`, `RecordsStoreClaim`, `ParseOriginLayout`→`OriginLayoutOf`, `UncommittedPaths`, `TrackingValues`, `ParseTrailerScanRecord`→`WarpSHATrailerOfCommit`).
   - Every caller is in fabricengine, and the diff updates them all; the core tests are updated too. Covered.
   - Outside fabric there is no caller. The `UncommittedPaths` hits in websterengine are a different function.
   - `docs/benchmarks/test-redundancy.md:610-611` names `TestParseTrailerScanRecord`. It is a measurement report, so it is exempt.
2. **Removed engine parsers** (`parseWorktreePorcelain`, `countNumstatLines`, `diffSizeOfNumstat`, `addedPatchLines`, `parseTrackedDirtyPaths`, `nulFields`, `sharesHistory`, `warpSHATrailerFormat*`).
   - No reference to any of them is left. At the base they appeared only in their production files, so no engine test referenced them. Covered.
   - The change description claims engine tests were removed with them; see finding 3.
3. **`ignoredPaths` signature, `worktreeDirty` detail, `allDirtyPaths` output.**
   - Every `ignoredPaths` caller in clone.go is updated.
   - Two callers use the `worktreeDirty` detail as message text: `warpclean.go:59` and `destroy.go:941`. The shape of the lines (`XY path`, `XY from -&gt; to`) is kept. Covered.
4. **Changed error wording** (`PathTracked`, `ignoresEveryPath`, `WorktreeTreeID`, `warpSeq`, `worktreelist`). No test in fabriccli, configcli, cmd/lym, webstercli or boardengine asserts the old fabric text; the `git ls-files` hits are test setup. Covered.
5. **Boundary guard and pinned list** (`cmd/lym/gitrepoboundary_test.go`).
   - Every new gitrepo method that calls a runner is pinned. `RefObject` calls only `ForEachRef`, so it is correctly absent.
   - The runner set matches `gitrepo.go`. `gitexecEntryPoints` matches gitexec's spawning functions; `VersionLine` and `CheckFloor` are not called from gitrepo. Covered.
6. **Destructive guard allowlist** (`cmd/lym/destructiveguard_test.go`).
   - The `worktreetree.go` entry is gone, and that file no longer calls `RemoveAll`.
   - The guard scans only `internal/fabricengine` (`destructiveGuardScanPackages`, line 60). The `os.RemoveAll` in `gitrepo/treereads.go` `WorktreeTree` removes a `lymtemp` directory it made itself, which the goal allows. Covered.
7. **`AheadBehind` and the new reads in package docs and pattern files.**
   - `gitrepo/doc.go` and the `ancestry.go` header are updated.
   - Of `pattern/PATTERN-gitrepo-client-boundary.md`, the "Checked calls" paragraph is updated, but the section's `Rule:` line and the bullet layout are left behind (findings 1 and 2).
   - The `PATTERN.md` one-liner still holds.
8. **Engine file headers and doc.go.**
   - The headers of `worktreelist.go`, `worktreetree.go`, `remoteleftover.go`, `dirtiness.go` and `pathtracked.go` still hold.
   - `fabricengine/doc.go` still holds at its "Git geometry and ref reads" passage (`--git-path hooks` now goes through gitrepo `HooksDir`) and at the ref-storage line 745.
   - Covered.
9. **Declared PATTERN changes.** The directive lists none, so there is nothing to land.
10. **Commit messages and departures.** The range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. The answer key asks for no bug fix, so no `Root-Cause:` is required. Nothing to judge.

**Findings**

1. LOW · consistency · `pattern/PATTERN-gitrepo-client-boundary.md:9-11`
   - The diff updates the "Checked calls" paragraph to allow `runChecked` "or its kin".
   - The section's `Rule:` line still says running git goes through "`gitexec.Run`/`runChecked`", and that `internal/gitrepo` local reads go "via `readGoGit` and `dotgit`".
   - It names neither the new runners nor the new local reads that run git, so the rule summary now contradicts the body the same diff changed.
   - Evidence: the background file's `Rule:` line (read in full) against diff 009 lines 15-20.
2. LOW · consistency · `pattern/PATTERN-gitrepo-client-boundary.md:16-18`
   - The new bullet is inserted between the first-parent-walk bullet and its continuation line "Each such method is pinned in `cmd/lym/gitrepoboundary_test.go`…".
   - That pin statement now belongs to the new bullet only. The first-parent and blame reads lose their stated pin, even though they are still pinned.
   - Evidence: diff 009 lines 5-12.
3. LOW · consistency · `_lym/landing/summary.md` ("## Tests")
   - It claims "Engine tests that fed hand-written git text to the removed parsers went with them".
   - No `internal/fabricengine` test file is in the diff. At the base, the removed parser names occur only in `detach.go`, `dirtiness.go`, `linechange.go` and `worktreelist.go`, not in any test file.
   - Evidence: the base `git grep` from the manifest, and the diff stat (no `internal/fabricengine/*_test.go`).

**Tool calls**

1. Grepped the repository for callers of the changed fabriccore functions and listed the destructive guard's roots and gitexec's exported functions. The context lacked callers outside fabric and the guard's scan scope.
2. Read the destructive guard's package walk, the `PATTERN.md` lines, and stale-name mentions in docs. The context lacked the guard's package loop and PATTERN.md.
3. Read `destructiveGuardScanPackages`, the engine `doc.go` mentions of git commands, and the headers of the changed engine files. The context lacked the scanned package list, doc.go and the file headers.
4. Read the `doc.go` passages at lines 596-615 and 738-750, and listed test files containing changed message phrases. The context lacked those passages and the tests asserting messages.
5. Grepped the tests in fabric and its importers for the changed fabric error texts. The context lacked the assertion lines.
6. Grepped for `worktreeDirty` callers that use its detail. The context lacked the consumers of the reshaped listing.

I created no throwaway repositories.
