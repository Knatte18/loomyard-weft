```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions.** These are the goal points of the board entry under `## Goal`. The record has no `Added after Discussion` entries.
- **G1:** give gate run files a retention bound like the trace logs' one, keeping what `lym gate report` needs for its window.
- **G2:** add the gate run files to `lym cleanup`'s `logs` segment.
- **G3:** find why the gates write so much new Go cache per day, such as per-worktree paths, flags or env that defeat sharing.
- **G4:** add a bounded trim of the Go build cache to `lym cleanup` or the dobby, for entries unused past a set age.

**Per change:**
- **C1** traces to G1. `internal/gateslot/runlog.go` splits the bounds: records keep 14 days, logs keep 3 days within a 4 GiB cap. It adds `SweepRunLog`/`sweepRunLog`, and `pruneRunLog` now calls the sweep. Reports read only the `.json` records (`gatecli/report.go:80`), and those keep the old window.
- **C2:** the changes to `internal/gateslot/doc.go`, the `runlog.go` comment on `WriteRunRecord`, and `runlog_test.go` (`TestWriteRunRecord` row, `TestSweepRunLog`, `seedRunLog`) are forced by C1.
- **C3** traces to G2. The `logs` segment in `internal/cleanupcli/segments.go` now calls `gateslot.SweepRunLog` over the Bolt checkout's gate run log.
- **C4:** the `cleanupcli/cli.go` help text, the `cleanupcli/doc.go` logs bullet, and the gate-log seeding and assertions in `cleanup_integration_test.go` are forced by C3.
- **C5** traces to G4. The new `internal/buildcache` package holds `Trim`, the scoper-keyed `trims` table, `locateGoCache` and `trimGoCache`, with `MaxUnused` set to one day.
- **C6:** the `buildcache` tests (`gotrim_test.go`, `buildcache_integration_test.go`, `testmain_test.go`) are forced by C5.
- **C7** traces to G4. The `buildcache` segment in `segments.go`, and the `ctx` parameter added to `primeSegments`/`segmentsOver` that bounds the `go env` child.
- **C8:** the `cli.go` help line, the `doc.go` buildcache bullet, the `GOCACHE` stand-in in `cleanupcli/testmain_test.go`, the `cli_test.go` segment-order and `t.Context()` changes, and the buildcache assertions in `cleanup_integration_test.go` are forced by C7.
- **C9:** the `docs/overview.md` package-tree line and cleanup-module paragraph are forced by C1/C3/C5/C7 making the old text stale.
- **C10:** commit `46f5777ac` rewraps comments and shortens the help text. It is a follow-up forced by C4/C8 and adds no new purpose.

**Per decision:**
- **G1:** built by C1, with C2.
- **G2:** built by C3, with C4.
- **G3:** no code change. The investigation's result is in the change description's "Why the Go cache grows" section: nothing in the gate's flags or env stops worktrees from sharing the cache. A conclusion of "no gate-side cause" needs no code change, so G3 is answered without a diff hunk. Judging whether that analysis holds belongs to the handler.
- **G4:** built by C5 and C7, with C6 and C8. It is placed in `lym cleanup`, which the entry allows.

**Findings:** none. Every hunk traces to G1, G2 or G4 or is forced by one that does, and every goal point is built or answered. No commit carries a `Pattern-Departure:` trailer, and none is needed for scope.

Tool calls: none. The diff, commit log, decision record, board entry and change description were already in context.
