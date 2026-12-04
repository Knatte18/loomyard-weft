## Goal

```markdown
## Seen (2026-12-04, landing gates on main)

`lym gate report` shows every `finalize` gate tier run on Neve and none on Septim, while `darn-write` and `code-burler-fix` tier runs reach the farm.
tier2 has no `farm: false`, `memory_mb` or `shared_build`, and `beam.gate_host` is unset (auto).
In the trace of a whole finalize tier2 run the toolchain probe that `placeTier` runs before the weighing is missing,
while the targeted same-head reruns probe and go to Septim; so `farmBar` (`internal/gatecli/farmroute.go`) bars the whole run.
No stays-local line is printed, because the line prints only when `asksForFarm()` is true.
Ruled out: plain worktree, `-overlay`, the tier's config, `gate_host`.
Left suspected: `e.inherited`, a gate slot inherited through Finalize's environment.
Each whole tier2 run takes 4–6 minutes on Neve under the parent lock, once per verify and once per bisection probe.

## Idea

- Find the `farmBar` branch that keeps a Finalize gate's tier runs local, and let them reach the farm when nothing outside the tier bars them.
- Log the bar's cause at every placement, also under auto, so a stay-local is visible in the gate's trace.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Scope: make every placement say why, chooser fix later

Decision: Option A. At every placement log to the trace at Info the farmBar cause, the placeTier cause, or the chooser's pick with both finishes, the run-time figures it used and both waits; print a stderr line whenever placeTier keeps a run local under auto. Also write the chooser's inputs, the farm's queue report included, into the tier run record, so a later read can recover the pick. Red-first: a call whose chooser keeps the run local must print and log why. File a board note to fix the chooser once a trace names the cause. No blind change to the chooser.

Rationale: The writer's records show farmBar did not fire and placeTier chose this machine for reasons nothing records; changing the chooser without the cause would be a guess.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
