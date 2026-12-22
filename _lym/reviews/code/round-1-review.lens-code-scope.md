```yaml
lens: code-scope
outcome: reported
```

Task: trace round 1's diff `c0bd9b424..HEAD` to the goal points of the decision record (lens `code-scope`).

The record holds only `## Goal`: no Decisions and no `Added after Discussion` entries.

**Per change: the decision it traces to**
- `gatecli/tenting.go` deleted, with the edits to `gatecli`'s build, run, tierrun, redfirst*, worktreebuild, cardverify and cli, and to `gaterun`: gate tiers and build steps.
- `cardverify/runner.go`, `websterengine/geometry.go`, `recordbatch.go`, `hubgeom/webstergeom.go`: card Verify lines.
- `driftengine` capture, compare and steprun, `driftcli/wiring.go`, `loomcli/driftwiring.go`: drift.
- `hardencli/cli.go`: hardener dev deploy.
- `languageconfig/renamecheck.go` and its wiring, `websterengine/renametooling.go`, `sourceformat`, `unusedimports/step.go`, `loomcli/formatstep.go`: rename and format checks, and language needs in a tent.
- `CodeRunConfinement` and its helpers removed from `shuttleengine`, `hubgeom/coderun.go` removed: shared plumbing of all the points above.
- `tenting.LineWithEnv`, `TentNames`, `shellName`, the names result of `RowTentSettings`, and `gateslot.HolderVars` removed: "Delete from `internal/tenting` only what this cut leaves unused", or forced by it.
- `hubgeom/tentaccounts.go` (new): forced. `TentAccounts` moved out of the deleted file and still serves session revival.
- `machinecli/restorebytes.go` and the `envkit.go` realignment: forced.
- README, docs, PATTERN files, the stencil line, `template.yaml`, doc comments and help text: the goal's docs point.
- Deleted, moved and rewritten tests: the goal's tests point. I saw no test that only asserts something is gone.
- Traces to none: no change.

**Per decision: the changes that build it**
- Gate tiers and builds, card Verify, drift, hardener deploy, rename and format checks: built as above.
- `verifytree` is unchanged because it never wrapped a run.
- Language needs in a tent: built in `languageconfig`. `langtable/tent.go` is unchanged because `tenting/agentcache.go` and `machinecli/restorebytes.go` still read it.
- Retire config keys that serve only the wrap: no change, and I found no such key.
- Leave the broker use in `farm.go`, the session wrap with `shuttle.tenting`, `docs/research` and `docs/benchmarks`: kept.
- Keep `GOTOOLCHAIN=local` and `-mod=readonly`: kept, `gocmdenv` is not in the diff.
- Delete only what the cut leaves unused in `internal/tenting`: built, with one open question (finding 1).
- Delete text that describes the removed part: built, except finding 2.

**Findings**
1. **LOW, scope, unconfirmed.** `internal/tenting/tenting.go`, about lines 429–443 and 516–573.
   - Summary: the inside-a-tent branches (`emptyAccountDir`, `emptyLoginFile`, the inside branch of `declaredGitShimDir`) may be left without a production user.
   - Evidence for: the base file at `c0bd9b424` says at line 529 "Only code a session started resolves a confinement inside a tent", and at line 565 "only a code run resolves a confinement there". The diff reworded these comments and kept the code. `shuttleengines/access.go:64` builds the in-process runner only outside a tent, and `access.go:89` refuses the in-process reed inside one.
   - Evidence against: `loomcli/wiring.go:670`, `burlercli/wiring.go:216` and `webstercli/wiring.go:349` build an in-process runner with no tent check in the spans I read. I did not trace whether their callers refuse earlier. If one can launch inside a tent, the code is still used and this finding falls.
2. **LOW, scope.** `internal/tenting/tenting.go:6-7` and `:328-331`.
   - Summary: the package doc and `ForAgent`'s doc still describe nested starts by code an agent or session starts, which reads as the removed code-run wrap.
   - Evidence: those lines, against the goal's point on deleting text that describes the removed part. If finding 1 falls, reword them to name the launch that remains.

I ran no test or gate in this fork.

**Tool calls**
1. Bash: `shuttleengines/access.go` and the `SetRevival` sites in `reedcli`, `loomcli` and `battencli`. My context lacked whether a launch or revival can run inside a tent.
2. Bash: the base comments of `tenting.go`, all runner constructors, and the inside-a-tent tests. My context lacked the full set of launch paths.
3. Bash: the runner wiring in `loomcli`, `burlercli` and `webstercli`, the broker branches, and the callers of `ForAgent`. My context lacked their tent checks.
4. Bash: the runner's start, open and relaunch entry points, and the `creelcli`, `pairteardown` and `orchcli` wiring. Same gap.
5. Skill `scribe:conversation`: the session-start hook asked for it after compaction.
6. Skill `scribe:prose`: same hook; its text was lost in compaction.
