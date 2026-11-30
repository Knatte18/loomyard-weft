## Goal

```markdown
## Seen

`docs/research/gate-cpu-study.md` (2026-11-30): `Finalize`'s tier0 runs all 217 packages, 104 s at the median, and `Finalize` held 31 of the 112 tier slot-hours of 11-26 to 11-30.
`darn-gate-time-cut` lets `Finalize` skip or narrow its gate only when the run's verify gates passed on the same tree and the parent did not move.

## Idea

When the parent moved, run `Finalize`'s tier0 only over the packages the merged change reaches: the run's diff together with what landed on the parent since the run forked, so a break between two landings that pass alone is still caught.
Keep the whole set for the upkeep gate.
This trades a check for time; the operator raised it on 2026-11-30 and decides it when promoting.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): Upkeep gate stays as it is

Decision: Build the plan as proposed: when Finalize's merge-in brings parent commits, the finalize key runs tier0 over the packages the diff from the task's pre-merge fork point reaches, through a new lym gate test --tier0-base flag, with tier1 and tier2 whole. The upkeep gate changes nothing in this run. The change description states that tier0 still runs whole at every adopt gate and at a Finalize with an unmoved parent and no other pass, and that no scheduled whole tier0 run on main exists. A whole tier0 run on main is left to a board note the parent files.

Rationale: Parent decision, 2026-11-30, the narrower reading: the hub has no upkeep key and the template's upkeep key runs only marked tests, so a whole tier0 there would be a new feature outside this task's aim of cutting gate time.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
