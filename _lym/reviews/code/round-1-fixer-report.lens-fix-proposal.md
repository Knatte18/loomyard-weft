```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (fix-proposal lens).

**Findings**

1. **MEDIUM** — F4, `contracts/stencils/autonomy/autonomy-kind-draft-offer.md` (new "except a task whose status is a run status … add it without comparing touches")
   - The proposal assumes a run-status task was always named on its run's own paths.
   - `hubboard.RunPathsReader` returns nil, or a partial read, when the run's worktree is not on this machine. Other cases are an unreadable origin record and a failed git read. Its doc comment says "the caller falls back to the task's touches".
   - In those cases `ExpectedOverlap` falls back to touches or labels, and the line's wait is label-only.
   - The orch is told to add that wait without comparing or filling touches, so it chains on a label alone. That is the chain the board entry sets out to end.
   - The stencil's exemption therefore states a behaviour the code does not hold.

2. **LOW** — F2, `internal/autonomyengine/release.go` `offerLine` ("%s overlaps %s")
   - The proposed wording says "overlaps" for every wait. `planOffers` also produces label-only waits where either side has no paths, and the line no longer tells them apart.
   - The stencil's rule that a wait with no paths on either side rests on a label alone now depends on the orch re-checking every named task with `lym board get`.
   - The old wording was wrong for path overlaps, but the new one hides the label-only case.

3. **LOW** — F7, `internal/hubboard/runpaths.go` (`warnRunPathsUnread` via `logger.Warn`)
   - The new caller `expectedPathsReader` in `triageNotes` runs on every dobby triage read. The same function already dedupes its read failures with `reads.Fail`/`reads.Recover` (a `logger.EpisodeSet`, "logged once per episode").
   - A persistently broken pair now logs a Warn on each tick and on each board command call. The proposal ignores the local convention for polling paths.
   - Evidence: `dobbytriage.go` (the `reads.Fail` calls) against `runpaths.go` `warnRunPathsUnread`.

4. **LOW** — F1, `internal/beamcli/dobbytriage.go` `expectedPathsReader`
   - The proposal moves git work (open pair, merge base, head, changed paths) and plan parsing into a recurring read path.
   - It runs once per started run per `triageNotes` call and is only cached within that call. A hub with many running tasks repeats that work every tick.
   - The review's "No hot path found" rejection covered only the board write path, not this one.
   - I did not check the tick frequency.

F3, F5, F6, F8 and F9: no case found where the proposal is wrong.

**Throwaway repositories:** none created.

**Tool calls:** none made. My context held everything the lens needed.
