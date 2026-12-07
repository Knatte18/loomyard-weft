## Goal

```markdown
## What was seen (2026-12-07)

In one walk of a hub's life inside its closed area, lym read `/proc/<n>/cgroup` about 3.3 million times,
the creel daemon over half of them (`docs/research/area-outside-needs-survey.md`, data in
`docs/research/platform/area-outside-needs-survey/data/walk-1/`).

## Idea

Find which loop reads every process's cgroup, and read it once per process, or only on a change,
so the daemons stop spending CPU on it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-1cd19f -->
- Ruled by arbiter on 2026-12-07, on finding F5, at round 1 at Code-Bouncer of run proc-cgroup-reads: The claim stands as structural. The description already says no counts were taken and that a pass makes at most one scan in place of N, and the outcome lines say only what the code does, so no figure is needed and no fixer work is left.
<!-- /lym:ruling arbiter-r1-1cd19f -->
