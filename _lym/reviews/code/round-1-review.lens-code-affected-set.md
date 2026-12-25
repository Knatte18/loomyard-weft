```yaml
lens: code-affected-set
outcome: reported
```

Task: review as the `code-affected-set` lens, meaning what the diff's changes force outside the lines it touches.

**Set per change**

1. **Action runner no longer removes its own record** (`actioncli/cli.go`): covered.
   - Readers: `runproc.List` and `Owners` prune a dead pid. `actioncli/stop.go:80` (`EndRecord`) and `fabriccli/anchordeps.go:269` (`ActionRunners`) read live records only.
   - `subjectPassSpared` in `runproc/end.go:139` is unaffected.
   - Text: `runproc/doc.go:25`, `PATTERN-child-processes.md:77` and `PATTERN-action-scripts.md` all agree with the new behaviour.
   - No test asserts the removal at exit.
2. **`parseReviewHeader`**: covered.
   - Callers of `ParseReview` (`shedadapters`, `parentseat`, `ParseCurrentReview`) keep the same signature and messages. So do callers of `CheckReviewRound` (`burlercli/validate.go:146`, `roundcheck.go:454`).
   - `PATTERN-sole-parsers.md:159` still holds, since `ParseReview`'s own parse is the one parse.
3. **`Geometry` constructors rule**: not covered. See F1 and F3.
4. **Told geometry, the three engines that take a `Location`**: covered. `PATTERN.md` is updated, and the package docs that say "never imports lymcwd" belong to packages that do not import it. `docs/overview.md`'s Cwd Resolution Invariant section makes no conflicting claim.
5. **Destruction chokepoint exceptions**: not covered. See F2.
6. **Config layers** (`StackLayers` callers and fan keys): covered.
   - The guard test comments and the `loomengine/config.go` comment are updated.
   - `docs/overview.md:2374` speaks of the four reviewer and fixer fan keys only and is still true.
   - The categories in `arras.go:188`, `motif.go:112` and `config.go:600` match the rule.
7. **Dobby alone under `--no-orch`**: covered (`adoptcli/doc.go:21`, `adoptcli/cli.go:88`, the `PATTERN.md` index line).
8. **Farm TCP wording**: covered. `farmdoc.go:20`, `farm.go:270`, `farmlisten/doc.go:6`, `farmlisten/run.go:80` and `docs/overview.md:1656` speak of the listener alone, and it opens none.
9. **Language-table exemption**: covered. The scan's exempt entry carries the same reason.
10. **Orch pane**: covered. `orchcli/doc.go:158` speaks of notices, and `orchengine/doc.go:98` of the watcher.
11. **One-repository hub**: covered (`hardencli/doc.go:13`, `fabriccore/cleanup.go:103`).
12. **Kit assertions**: not covered. See F4.
13. **Tolerant records**: covered (the `loomengine/arbiter.go:161` doc agrees).
14. **PR-Review comments**: covered. No recipe, doc or fixture still holds the old sentence.
15. **Gate markers**: covered. The `//lym:watch` globs reach one level below the deepest `lymnet` Go file, and `scankit` is included.
16. **Rubric items**
    - Stencil wording: no stencil changed.
    - Declared PATTERN changes: none declared.
    - Commit messages: no `Pattern-Departure:` trailer, and none is needed for the changes above.

**Findings**

- **F1. MEDIUM, consistency, `internal/cliwire/doc.go:25`**
  - Summary: the package doc still states the old rule: "internal/hubgeom and internal/standalonegeom remain the only Geometry-struct constructors." The changed rule lists several other production builders. The diff corrected the same sentence in `burlerengine/doc.go` and missed this one. The board entry asks for restatements to be corrected.
  - Evidence: `internal/cliwire/doc.go:23-25`, `pattern/PATTERN-cwd-resolution.md:50-59`.
  - Weaker restatement: `docs/overview.md:3298` calls the two packages "the two constructors that tell it".
- **F2. MEDIUM, consistency, `internal/fabricengine/doc.go:15`**
  - Summary: the package doc still says "destroy.go is the one file that performs a destructive primitive", with no exceptions. The rule now admits four kinds of removal in other files, and the diff reworded the same claim in the header of `destructiveguard_test.go`.
  - Same stale claim: `internal/fabricengine/destroy.go:1` ("holds every destructive primitive of package fabricengine").
  - Evidence: those two lines, `pattern/PATTERN-fabric-boundary.md:131-145`, and removals such as `internal/fabricengine/mergestate.go:84`.
- **F3. LOW, scope, `pattern/PATTERN-cwd-resolution.md:50`**
  - Summary: the new exception list for production code leaves out a builder. `internal/reedengine/overlay.go:299` builds a `reedengine.Geometry{SocketKey: socketKey}` for its scanner.
  - Evidence: `internal/reedengine/overlay.go:299`; no bullet names `reedengine`.
- **F4. LOW, scope, `pattern/PATTERN-test-isolation.md:263`**
  - Summary: the new exception list for kit assertions is presented as complete but misses kits that fail a test on something other than their own setup.
  - Evidence:
    - `internal/testkit/formkit/formkit.go:75-82`: `Find` fails when the page under test holds no matching form.
    - `internal/testkit/testmain/pushers.go:44`: `t.Errorf` when a pusher outlives its kill.
    - `lymnet/testkit/farmkit/farmkit.go:101`: `t.Errorf` when the listener's `Run` ends with an error.

**Tool calls**
1. Grep and read of the `cliwire` doc, the overview's constructor lines, runner-record wording and old PR-Review wording. My context held only single matched lines, or nothing.
2. Grep for restatements of the destruction, `lymcwd` import and `--no-orch` rules. These had not been searched outside the changed files.
3. Grep for restatements of the farm TCP, `StackLayers`, `refs/lym/`, orch pane, kit and review-parser rules. My context held only partial searches.

I created no throwaway repository.
