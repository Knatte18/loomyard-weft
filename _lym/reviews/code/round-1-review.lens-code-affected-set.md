```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens.

**Set per change**

1. **`auditClusterRound` / `auditFixRound` judge by the target (new messages, `ForkAudit.Target`)**
   - Covered: `acceptReview`, `concludeHalf`, `conclude_test.go`, `engine_test.go`, `cluster_test.go`, `burlercli`'s `clusterWarnings` output. `smoke_cluster_test.go` still matches "nested spawn call".
   - Not covered: a comment in `forkaudit.go` (finding 4).
2. **`mutatingGitCommands`, `gitconfig.go` and the three removed tests**
   - Covered: no reference is left in Go, docs, stencils or `pattern/`.
   - `docs/benchmarks/test-redundancy.md` lists older test names from a dated measurement and was already out of date, so this is no finding.
3. **`Seat.ForkTargetDir` / `Spec.ForkTargetDir`, set by `withForkTarget`**
   - Covered: `Review`, `Fix`, `SeatTables`, `seatSpec`, `Prepare`, the parity seat catalog.
   - Not covered: `ProbeReview`, `ResumeReview`, `ProbeFix`, `ResumeFix`, and through them the relaunch (finding 2). The `SeatTables` docstring is also wrong now (finding 3).
4. **The `hook-fork-target` verb**
   - Covered: `cli.go` registration, the resolution skip and its docs, `shuttleengines` and its doc, the `claudeengine` doc, the overview, `settings_test.go`.
   - No `pattern/` entry lists all hook verbs. The hook is not in the launch manifest, but it guards forks, which only Claude can run.
5. **`await-forks` now writes `fork-target.json`**
   - Covered: verb help, file headers, `shuttleengine/doc.go`, the overview. The engine's fork-wait block says nothing that became false.
6. **Usage keys `review_warnings` and `fix_warnings`**
   - Covered: writers, both producer tests, `shedadapters/doc.go`. No other reader or schema in the repository names the record's keys.
7. **New package `gitmark`**
   - Covered: overview, package doc, `TestMain`. It calls existing `gitrepo` methods only, so the pinned-method list does not change. The raw-git scan covers only `weaverengine`.
8. **`shuttleengine` tests now spawn git**
   - Covered: `HermeticGitEnv` was added, as PATTERN-test-isolation asks.
9. **Fork stencils**
   - Covered: both boilerplates changed alike. The dropped rules are the ones the entry asks to cut, and the read-only, `.scratch`, push and removal rules stay.
10. **`.scratch` as a meaning in code**
    - Not covered: PATTERN-code-conventions (finding 1).
11. **Declared PATTERN changes and trailers**
    - None declared. `Root-Cause:` names the defect the diff removes, and the `Loosened-Check:` trailers name the removed tests and rows.

**Findings**

1. **BLOCKING, consistency, `internal/burlerengine/forkcommands.go` (`placementOf`)**
   - Summary: the diff repeats the path name `.scratch` instead of using one declared constant.
   - `placementOf` compares against the bare literal `".scratch"`, and `internal/shuttleengine/forktarget.go:50` declares a new private `scratchDirName` for the same directory. The two must agree: one decides what is a throwaway repository, the other what the comparison ignores.
   - PATTERN-code-conventions says: "one named constant, declared once and referenced everywhere, never a repeated literal". The severity comes from the constraint rule, not from the impact. Older copies exist in `fabricengine/gitexclude.go:101` and `cleanupcli/scratch.go:20`.
   - Fix: export one constant that both new sites use.
   - Evidence: `forkcommands.go:263`, `forktarget.go:50`, `pattern/PATTERN-code-conventions.md` "Named constants".

2. **MEDIUM, scope, `internal/burlerengine/fix.go` (`ProbeFix`, `ResumeFix`) and `internal/burlerengine/review.go` (`ProbeReview`, `ResumeReview`)**
   - Summary: the probe and resume tables never get the fork target, so a resumed half that is relaunched loses the hook.
   - `withForkTarget` wraps only the tables in `Review`, `Fix` and `SeatTables`. An attached run takes its spec from the probed table (`attach.go`, `reconstruct`: "spec is the caller's own normalized spec").
   - `relaunchForReprompt` copies `run.spec` and calls `Prepare` again, which rewrites `settings.json` without the hook when `ForkTargetDir` is empty.
   - Forks spawned after that relaunch are not marked. With no earlier wave the round only warns that the target was not compared; with an earlier closed wave their changes pass with no warning at all.
   - It needs a restart of lym, a lost strand and a re-prompt before the forks, so it is rare.
   - Fix: apply `withForkTarget` in `probeTable` and in the two fix probe and resume tables.
   - Evidence: `review.go` `probeTable`/`ResumeReview`, `fix.go` `ProbeFix`/`ResumeFix`, `shuttleengine/attach.go` `reconstruct`, `shuttleengine/relaunch.go:64`, `claudeengine.go:325`.

3. **LOW, consistency, `internal/burlerengine/review.go` (`SeatTables`)**
   - Summary: the docstring says "The fix table is the one ProbeFix builds", which the diff made false.
   - `SeatTables` now wraps the fix table in `withForkTarget` and `ProbeFix` does not. The fix for finding 2 also settles this one.
   - Evidence: `review.go` `SeatTables`, `fix.go` `ProbeFix`.

4. **LOW, consistency, `internal/shuttleengine/forkaudit.go:23`**
   - Summary: the `ParentBashCommands` comment still says "caller classifies git-mutating or disallowed", but the diff removed the only such classifier.
   - The diff corrected the same claim in the `ForkReport` comment a few lines below and left this one.
   - Fix: drop the parenthesis.
   - Evidence: `forkaudit.go:23` and the changed line in the `ForkReport` comment.

**Tool calls** (4, no throwaway repository created)

1. Searched for readers of the usage keys, hook verb mentions and fork-audit wording in docs: the context held no search for those.
2. Searched the manifest items, guard test lists, `SeatTables` callers and run-directory docs: the context lacked them.
3. Read PATTERN-test-isolation and searched `pattern/` for `scratch`: the earlier output was cut before it. The same call asked for PATTERN-run-records, but its output was cut too, so I did not judge against that entry.
4. Read `attach.go` `reconstruct`, the redundancy benchmark and the raw-git guard, and searched for the removed names: the context lacked how an attached run gets its spec.
