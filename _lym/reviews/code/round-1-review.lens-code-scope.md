```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, so the decisions are the goal points of the board entry under `## Goal`:
- **G0**: operator decision. P0 is the hub value, and there is no separate hub-wide beam value.
- **G1**: the per-task chain ends at P0, then the template. The hub default takes no part.
- **G2**: reconcile moves any value the hub default holds into P0 where P0 leaves the key unset, and drops it from the hub default.
- **G3**: `lym config beam --layer default` refuses these keys and names P0's worktree layer.
- **G4**: the README Settings table and the docs drop "hub-wide" for beam keys, and P0's row is the hub's value.
- **G5**: weigh `beam.max_runs` the same way.
- **G6**: `beam.hub_max_runs` stays as it is.

**Per change**
- **C1 lookup ends at the chain's anchors, then the template** (`dobbyengine/tasksetting.go`, `hubgeom/tasksetting.go`, and their tests): traces to G1 and G0.
  - The comment updates in `landingshed/deps.go`, `loomcli/landingdeps.go`, `hubgeom/beammodes.go` and the `TestBeamModes` expectation change are forced by C1.
- **C2 shared per-task key list** (`beamsetting.TaskKeys`, `dobbyengine.TaskSettingKeys`, the loops in `dobbyengine/config.go`): forced by C4, which needs one named key list for `DefaultDenied`.
- **C3 board source text "hub-wide" becomes "default"** (`boardengine/beammodes.go`, `boardengine/doc.go`): traces to G4.
- **C4 `configreg.Module.DefaultDenied` and the refusal in `refuseDefaultDenied`** on `--set` and editor save (`configcli/hubwide.go`, `configcli/doc.go`, `configcli_test.go`): traces to G3.
- **C5 the prime seed leaves the per-task keys out** (`configsync.withoutDefaultDenied`, plus two test rows): forced by G2 and G3. Without it, seeding an absent hub default from the prime would put back the keys G2 drops.
- **C6 the reconcile move step** (`dobbyengine/hubdefaults.go` and its test, `hubreconcile/beamdefaults.go`, `walk.go`, `doc.go`, `ensure_integration_test.go`): traces to G2.
  - It is built as a walk step rather than a reinterpretation, which the `Pattern-Departure: PATTERN-config-layers` trailer on a37cae2ec explains.
- **C7 ways forward that named `--layer default` for `pull_request` now name the prime's worktree** (`dobbyengine/reinterpret.go`, `fabricengine/pushclassified.go`, `landingshed/finalize_pr.go`, and their tests): forced by C4, since the old text now points at a refused write. Also traces to G3.
- **C8 template comment on `pull_request`** (`dobbyengine/template.yaml`): traces to G1 and G4.
- **C9 `pattern/PATTERN-config-layers.md`**: forced by C1, C4 and C6, and it records the G5 reasoning.
- **C10 commit 7e4767879, comment line re-breaks** in `configcli/doc.go`, `configcli/hubwide.go`, `hubreconcile/beamdefaults.go` and `hubreconcile/doc.go`: forced, as formatting of the traced changes. It touches only files those changes already edit.

**Per decision**
- **G0**: C1.
- **G1**: C1 and C8.
- **G2**: C6, with C5 forced by it.
- **G3**: C4 and C7.
- **G4**: C3 and C8. The rendered board text no longer says "hub-wide". The grep found no other "hub-wide" beam text in `boardengine`, and the leftover grep over `docs/overview.md` found none either.
- **G5**: weighed, with the decision to keep the hub default recorded in `pattern/PATTERN-config-layers.md`, the `boardengine.SettingValue.SetBy` comment, the `readMaxRuns` comment and the summary's Design decisions. No code change, which matches the outcome of the weighing.
- **G6**: no hunk touches `hub_max_runs` (diffstat and pieces read). Holds.

**Findings:** none. Every change traces to a goal point, is forced by a traced change, or is covered by the departure trailer. Every goal point has a change building it, or for G5 and G6 a recorded weighing or a deliberate no-op.

Tool calls:
1. `grep` for "hub-wide" in `boardengine` sources, and `git show --stat 7e4767879`. My context had neither the rendered-text leftovers in `boardengine` beyond the diff nor the file list of the last commit.
