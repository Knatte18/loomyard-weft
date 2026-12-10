```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find everything outside its lines that calls, reads, documents or asserts it, and report what the diff leaves wrong.

**Affected set per change, and whether the diff covers it**
- **`seedStencilsAt` gains a `startBoardPusher` parameter:** its only production caller is `cmd/lym/stencilseed.go:62`, and both test calls are in `stencilseed_integration_test.go` (88, 250). All are updated, and so is the file header. Covered.
- **New `runpusher.Deps.Replaced` and the replaced-binary exit:** `NewDeps` fills it. The fake in `run_test.go` is updated. `runpusher/doc.go:69-70`, the `Run` doc, the `loomcli/pusher.go:59-60` help and `pattern/PATTERN-pair-remote.md:32-33` all describe it. Covered. The `PATTERN.md` one-liner for pair-remote does not need the detail.
- **`owedLine` output for the board when no pusher tried it:** the only assertion is `pushsummary_test.go`, which is updated. The function doc is updated. The package doc's push-summary section (`internal/dobbyengine/doc.go:684-690`) still lists only "no attempt yet" and says nothing of the board's way forward. Not covered (finding 3).
- **`dobbyengine` imports `fabriccore` and `fabriclayout`:** `seam_enforcement_test.go`'s allowlist is widened. Neither package imports `lymcwd` or a CLI package, since their production imports are only `fabriclayout`, `lymdirs` and `weftname`. The Told-Geometry rule therefore still holds. The widening has no `Loosened-Check:` trailer (finding 1).
- **`Deps.DrivenDescribe`, `DrivenDescribeDeps`, `State.DrivenDescribes`, and `RunParent` wired for every dobby:** `RunParent` has one production writer (`beamcli/dobbydeps.go:651`), and the only readers are dobbyengine's `describes`, `drivenDescribed` and `describedBeamOf`. Covered.
  - The `loop.go` Deps docs, the `tidy.go` `countLandings` doc and parts of `doc.go:610-634` are updated.
  - `doc.go:625-626` still names `Deps.BeamDescribe.Findings` and `Deps.BeamDescribe.Record` as the only check and record path. A driven beam goes through its `DrivenDescribeDeps.Describe` instead. Not covered (finding 2).
- **`describe_test` row renamed `IntoDrivenBeam` → `IntoAnotherBeam`:** nothing outside the test refers to the row. Covered.
- **The doc comment of `beamawait.go` `refuse`:** it matches the `StartCommand` wiring (`loomcli/pawlwiring.go:165-172`, `landingDobbyStartCommand`). Covered.
- **The declared PATTERN changes, the "Declared PATTERN changes landed" check:** the directive declares none, so nothing is owed. The one undeclared edit, `PATTERN-pair-remote.md`, agrees with the code.
- **Commit messages:** `a52457f72` is a one-line `fix:` subject with no body, no reason and no trailer. The other three commits carry prose bodies and `Root-Cause:` trailers. This is folded into finding 1.
- **Stencil wording:** the diff changes no stencil. Nothing owed.

**Findings**

1. **MEDIUM · consistency · `internal/dobbyengine/seam_enforcement_test.go:29-30`**
   - **Summary:** the import allowlist in a test that exists at the review base is widened with `fabriccore` and `fabriclayout`. No commit in the range carries a `Loosened-Check:` trailer naming the widening and its cause; `a52457f72`'s message is the subject line alone.
   - **Evidence:** the diff hunk at `seam_enforcement_test.go:26-30` and `git log` of the range for `a52457f72`.
   - **Fix:** add the trailer on a new commit. A reachable cause: the production imports of both packages are only `fabriclayout`, `lymdirs` and `weftname`, so neither brings in `lymcwd` or a CLI package. Alternatively, have the caller hand `owedLine` the way-forward text through `Deps.PushSummary` so the allowlist stays as it was.

2. **LOW · consistency · `internal/dobbyengine/doc.go:625-626`**
   - **Summary:** the package doc still says dobby checks the draft through `Deps.BeamDescribe.Findings` and records it through `Deps.BeamDescribe.Record`. A driven beam's draft goes through its `DrivenDescribeDeps.Describe` seams (`describe.go` `settleDescribe`, which uses `t.seams.Record` and `t.seams.Findings`).
   - **Evidence:** `doc.go:625-626` beside the diff's `describe.go` hunks.
   - **Fix:** name the beam's rewrite seams the way line 618 already does for the pull request read.

3. **LOW · consistency · `internal/dobbyengine/doc.go:686-688`**
   - **Summary:** the push summary's package doc lists "no attempt yet" as the reason for an owed branch. It does not say that the board's no-attempt line now names `lym board sync` from the prime worktree as its way forward, a behaviour `owedLine` gained in this diff.
   - **Evidence:** `doc.go:686-688` against `pushsummary.go` `owedLine`, the `entry.LastAttempt.IsZero() &amp;&amp; key == pushledger.BoardKey` case.
   - **Fix:** add that clause to the doc.

No throwaway repository was created.

Tool calls:
1. Searched for the callers of `seedStencilsAt`, the uses of the "no pusher has tried it yet" text, the "rewrites nothing" doc claims and the replaced-binary wording. The context had the definitions but not a repository-wide caller and doc search.
2. Searched `dobbyengine/doc.go` for the describe and push-summary passages, pattern files for seed-push rules, and production `RunParent` writers. The context held only the package doc's diff hunks, not the untouched lines around them.
3. Read `dobbyengine/doc.go:620-632` and `:680-700`, `runpusher/doc.go:60-72`, and the pusher lines in `hubevents/doc.go`. These were needed to check the untouched doc lines next to the changed ones.
