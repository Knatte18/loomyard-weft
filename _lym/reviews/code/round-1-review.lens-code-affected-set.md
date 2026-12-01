```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what reads, calls or describes it, and whether the diff keeps that set right.

**Per change: the set found, covered or not**

- **New `beam.plan_ahead` key in `beamsetting.TaskKeys` / `dobbyengine.TaskSettingKeys`**
  - Readers: `config.go` `LoadConfig` and `CheckLocalValues`, `hubdefaults.go` `HubDefaultSettings`, `configreg.go:154` (`DefaultDenied`, `CheckValues`), `boardcli/runsettings.go` (through `configreg`), `template.yaml`, `boardcli/cli.go` help, `PATTERN-config-layers.md` per-task section.
  - Covered. A bool passes `checkTaskSetting`, and `hubgeom/beammodes.go` reads only its own named keys, so the new key forces nothing there.
- **`LookupPlanAhead` reading `run_settings` first**
  - Set: `PATTERN-config-layers.md` per-task section (bullet added), `dobbyengine/doc.go` landing-notice section (updated), `tasksetting.go` header (updated).
  - Covered.
- **`ApproveSeamKey`, `ApproveSeamPlan` and `ApproveSeamDiscussion` constants**
  - Set: the `entries_bouncer.go` constructor switch and refusal (updated), `loomrecipe/names.go` `PastPlanApproval` (updated), `shedbuild/planahead.go` (new).
  - `entries_bouncer.go:124` `configRejectUnknown(... "approve_seam" ...)` still uses the literal: not covered (F1).
- **`TaskView.PlanAhead`, `heldByEntry` and `dependenciesHold`**
  - Readers: `starts.go` `startReady` and `heldStart` branch, `view.go` `BuildView`, `dobbyreads.go` `DobbyTasks`, `parked.go` (reads `RunView.DependencyPending`, not `TaskView`, so unaffected), `dobbyengine/doc.go` start bullet (updated).
  - Covered.
- **`RunView.AheadMarked`**
  - Writer: `dobbyreads.go` `DobbyRuns`. Readers: `countsAhead` in `starts.go` and `view.go`. Doc comment of `DobbyRuns` updated.
  - Covered.
- **`WaitingTask.PlanAhead` / `AtPlanAheadMax` and `Ready()`**
  - Readers: `battencli/overviewdobby.go` (lines 54 and 90 lay out and draw the lines; `dobbyTaskWait` updated), the JSON of `lym beam status`.
  - The `lym beam status` help in `internal/beamcli/cli.go:339-344` lists what a waiting task waits on and was not updated: not covered (F2).
- **New view wording** ("ready to start ahead of dependencies", "runs ahead of their dependencies at `beam.max_runs`")
  - Set: `TestDobbyLines` (updated), the `beamcli` status help (stale, F2).
- **`loomrecipe.Expanded` (new export)**
  - Caller: `battencli` `planAheadReader.rows`, so it is reachable from production. The `names.go` file header is updated.
  - Covered.
- **`shedbuild` `HoldsRow`, `WritesDiscussion` and `PlannedRows`**
  - `shedbuild/doc.go` gains a "Plan-ahead facts" section.
  - Covered.
- **Dependency-hold wording in docs**
  - `dobbyengine/doc.go:83` (updated), `heddleengine/glossary.md` "parked run" (still accurate), `runfsm/act.go:189` reason text (still accurate).
  - Covered.
- **Commit messages and trailers**
  - The `Loosened-Check:` trailer on `f095f4af8` names `TestStartReady_PlanAhead`, a test added inside this range. The rubric's loosened-check rule covers only tests that exist at the review base, so this is no finding.
  - There are no `Pattern-Departure:` or `Root-Cause:` trailers.
- **Declared PATTERN changes**
  - None are declared in the directive, so nothing is owed.
  - `pattern/PATTERN-config-layers.md` is edited only in its background text.

**Findings**

- **F1**
  - severity: LOW, class: consistency
  - location: `internal/shedrecipe/entries_bouncer.go:124`
  - summary: The diff adds `ApproveSeamKey` for the `approve_seam` config key. The Bouncer constructor's `configRejectUnknown` list in the same file still spells the key as the literal `"approve_seam"`, so the key's name is held in two places. That breaks PATTERN-code-conventions: a name that can go stale is one named constant.
  - evidence: `internal/shedrecipe/entries_bouncer.go:18` (`const ApproveSeamKey = "approve_seam"`) beside line 124, `configRejectUnknown(cfg, ..., "approve_seam", ...)`.
- **F2**
  - severity: LOW, class: consistency
  - location: `internal/beamcli/cli.go:339-344`
  - summary: The `lym beam status` help lists what a released task waits on and what a ready task shows. It does not mention either case the diff adds: a task shown ready to start ahead of its open dependencies, and a task held while runs ahead of their dependencies fill `beam.max_runs`. As the help stands, an operator reads that open dependencies always hold a task.
  - evidence: `internal/beamcli/cli.go:343-344`: "each released task it has not started with what the task waits on -- open dependencies, another machine's ownership, … `beam.max_runs` or `beam.hub_max_runs`". Compare `internal/battencli/overviewdobby.go:146-147,179-180` in the diff.

**Tool calls**
1. A grep for docs and code that list the per-task keys, for literal `approve_seam` and `"discussion"` seam strings, and for prose about dependency holds. The manifest had none of these.
2. A grep for `approve_seam` in `loomrecipe`, `loomcli`, `shedengine` and `battencli`, the key lists in the beam-modes readers, and the readers of `WaitingTask`. These sit one hop beyond the manifest.
3. A read of `overviewdobby.go:50-100` and a grep for docs that use the view's wording, to see how the new `WaitingTask` fields are drawn.
4. A read of the `lym beam status` help in `beamcli/cli.go:335-360` and a glossary grep. This is the CLI help that lists the waiting reasons, which the manifest lacked.
