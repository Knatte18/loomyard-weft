# Relevant files

- `contracts/recipes/jacquard-recipe.yaml` — the rows the three new rows join, with Plan-Bouncer's `on_done` and `amendment_target`
- `contracts/recipes/tapestry-recipe.yaml` — runs jacquard's rows inline through its Jacquard block
- `internal/shedrecipe/registry.go` — the one producer map the new engines join
- `internal/landingshed/parentalign.go` `ParentAlign` — the merge and merge record Dependency-Await reuses
- `internal/landingshed/fixer.go` `FixerMode`, `FixerInputs` — the fixer modes the ahead-align mode joins
- `internal/landingshed/mergerecord.go` `MergeRecord` — the merge record later rows read
- `internal/loomshed/amendment.go` `AppendAmendment` — the plan amendment record the re-align routes through
- `internal/driftengine/doc.go` — baseline capture with backups, which Dependency-Await re-runs
- `internal/dobbyengine/starts.go` — readiness and slot counting the plan-ahead start and the parked exemption change
- `internal/dobbyengine/passes.go` — the run view's `NoSlot` and the pass order a parked resume joins
- `internal/boardengine/dependency.go` `Dependencies.Pending` — the build condition that keeps its meaning
- `internal/boardengine/render.go` — the At cell and meta line the plan-ahead mark joins
- `internal/runfsm/state.go` — the states `Parked` joins
- `internal/loomengine/plan.go` `PlanTable` — Plan-Write's inputs, which gain the snapshots
- `internal/planparser/approve.go` `SetApproved` — the approved flag a snapshot checks
- `internal/loomcli/peers.go` — reads other runs' records only from local worktrees
- `contracts/specs/loom-plan-spec.md` — the plan gate's `path-missing` and glyph checks the exemption bends
- `internal/shedengine/doc.go` — a Yield persists nothing, so the park needs its own mark
