```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected set of the worktree-step change (lens code-affected-set).

**Affected set, per change**

1. **New entry in `outsideRunSteps`: a new step name in the `StepsWarning` value**
   - Producers `outsideRunStepsWarning`, `stepsWarning`, `addedStepsWarnings`, `report` and `filedStepsWarning` loop over the table or pass the string on. Covered, no edit needed.
   - Readers `internal/boardcli/cli.go:264,701,777,1172`, `internal/hubview/boardwrite.go:215,346` and `internal/loomcli/raddlewiring.go:263` pass the text on without matching on step names. Covered.
   - Field docs at `siblings.go:119,177,196` and `board.go:864` describe the steps generically or by one example ("cloning a hub for one"). Still true.
   - Warning format string: unchanged. Its exception names only config and task creation, so a worktree step falls outside it. Consistent.

2. **Tests that assert the warning**
   - `outsidesteps_test.go`: `allSteps` and `everyStep` are updated together, and every row that uses them still expects the right list. Covered.
   - `outsidesteps_test.go:184` (`KindNewToAnUnchangedBodyWarns`) and `raddlefile_test.go:188`: neither body mentions a worktree, so the expected text still holds. Covered.
   - My search of one-line `"body":` literals in the `boardengine`, `boardcli` and `hubview` tests found no other body that names a worktree or another hub.

3. **Statement of the limit in `doc.go` and the `outsidesteps.go` header and doc comment**
   - All three list the new step. Covered.
   - `internal/fabriccli/doc.go:151` and `roleguard.go:351`: the guard refuses `add` and `remove` to a task session on a real hub, and `creel.sandbox_hubs` plays no part in it. The new text agrees. Behaviour unchanged, no edit forced.
   - `internal/creelconfig/doc.go`, `config.go` and `template.yaml`, `internal/sandboxhub/doc.go`, `docs/overview.md:455` and the hub list near `docs/overview.md:1576`, and `internal/boardcli/doc.go`: these list what a run may do on a sandbox hub, and none claims it may add a worktree. Still true.
   - `docs/research/csharp-farm-trial.md:20` says the orch makes such a worktree. Agrees.
   - `contracts/stencils/loom/loom-fragment-run-limits.md`: does not list the worktree limit, nor hub cloning, which the warning already named before this change. It speaks to a run's writers and reviewers, not to a board entry's writer, and what a run is refused did not change. Not forced by the diff.

4. **Rule documents**
   - `PATTERN.md` and `pattern/`: no entry describes the steps warning. No entry is declared changed, and none needs to change.
   - `PATTERN-one-job-text`: no shipped agent text is changed or duplicated.
   - `PATTERN-refusal-way-forward`: binds only the weaver, shed and loom packages. The warning names a way forward anyway.

5. **Stencils and commit message**
   - No stencil is changed, so "Stencil wording" does not apply.
   - Commit `50ccc53fa` carries no trailer and makes no measured claim. It departs from nothing in the answer key that would need one.

**Findings**

None. The diff leaves no member of the set wrong.

**Tool calls**

1. One combined grep: every asserter of the warning's wording, the body `raddlePart` builds, one-line test bodies naming a worktree or another hub, and PATTERN mentions of `boardengine`. My context held the warning row in `raddlefile_test.go` but not the `raddlePart` body, and no search of other tests' bodies or of the `pattern/` files.

No throwaway repository was created.
