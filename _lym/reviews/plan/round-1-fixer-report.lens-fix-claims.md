```yaml
lens: fix-claims
outcome: reported
```

The change set mostly holds against the code at HEAD, but six claims don't: two are MEDIUM and four are LOW.

**MEDIUM**

1. **Card 7, seam-test paragraph.** The claim is that `TestPull_WeftDivergedWarpAdvancesCleanly` "asserts the phases read (`pre_lock`, `origin`, `under_lock`, then `origin` for warp)". That list can't happen. `runRule` adds a phase to `snapshot.Phases` only if it isn't already there (`executor.go:142-143`, `!slices.Contains(snapshot.Phases, latest)`). The warp arm's second `origin` request is never recorded, so the most the row can see is `[pre_lock, origin, under_lock]`. As written, the assertion would fail.

2. **Card 8, Bolt pull step 3.** The card says the under-lock field reads "the upstream, then the head and the commits each side lacks", and step 4 then decides on the failed fetch. Today a failed fetch is judged first and reads only `repo.UpstreamSHA()` before it returns (`bolt.go:329-335`). The head read and the two `CommitsNotIn` reads run only after a successful fetch. So on a failed fetch the planned flow starts more git processes than today. That breaks D2's promise, which the overview's "One shape of core rule" bullet restates.

**LOW**

3. **Card 8, D12 bullet on `TestWorktreeSeam_Events`.** The card says the file's `internal/fabriccli` use sits in "its clone subtests (`CloneAndWire`, the clone verb's `Command`)". The pull-warning subtest also runs `fabriccli.Command()` with `pull` (`worktreeseam_integration_test.go:469`). Handing that use to the add-and-clone part (D9) misses it.

4. **Card 8, same bullet.** The card says "the Bolt pull row's commits move onto a board path no replayer claims". They already sit on one: `moved.txt` on the records repo's `main` (`worktreeseam_integration_test.go:431-432`), and the reconcile row uses `moved/bolt.txt` (`:543`). Dropping the call at `:204` needs no move, so the step describes work that doesn't exist.

5. **Card 6, ImpactSummary.** It names the replay's callers as "the pull, the Bolt pull and the records push's retry". The origin reconcile's moves also call `replayBolt` and `replayWeft` (`originreconcilemoves.go:257-259`), so the list is incomplete. That caller handles `ErrReplayDirty` itself (`:269`), so the new outcome class doesn't affect it.

6. **Card 5, `EndedSet` bullet.** "An entry only local Bolt holds is not ended" is said to be held by "an absent slug is returned absent and no history commit holds it". The card's `TestEndedRuns` rows include no case of an absent slug that no history commit holds: the history rows are ended→done, live→removed and mismatched stamp→absent. Only the tip half is held, so the deletion's successor is overstated. The fix is to add that row or reword.

Claims I checked that hold:
- `installRunRecordPaths` already sets `StatusFile`.
- `ErrReplayConflict` already maps to `OutcomeReplayConflict` (`executor.go:204`).
- The push retry turns `ErrReplayDirty` into its own answer (`pushclassified.go:1093`, `:1190`).
- `pairOnBoth`'s rows commit only paths no run owns: `from-first.txt`, `later.txt`, `second.txt`, `owner.txt`.
- `PullThenCommitWritten` records `file_written` and `commit_created`.
- `oneRepoBoardSlugs` has one caller (`:501`).
- The `EndedSet` and Finalize row names quoted in card 5 match the test file.

Tool calls I made:
- Grep of the replay and `ErrReplayDirty` callers, plus the commits and `fabriccli` uses in `worktreeseam_integration_test.go`: my context lacked the callers outside the files already read, and that file's subtest bodies.
- Read of `originreconcilemoves.go:240-280`, the `rec` uses in `PullThenCommitWritten`, and `onerepository_lifecycle_integration_test.go:571-695`: my context lacked the origin reconcile's replay handling, the write's mutation entries, and the remaining one-repository subtests' paths.
- Grep of `Phases` in `executor.go` and `snapshotread.go`: my context lacked how `runRule` records repeated phase requests.
