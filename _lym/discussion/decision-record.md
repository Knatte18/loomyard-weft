## Goal

```markdown
Imported from [issue #444](https://github.com/Knatte18/loomyard/issues/444).

## Seen

A beam task's Finalize row ran its gate (tier 0 and tier 1, scope all) three times in a row,
about 23 minutes of test wall time in total, before the task could land.
Its parent branch moved twice while it waited:

- 17:54 a sibling task landed a code change on the beam branch;
- 18:26 another sibling landed a change touching only `*.md` files under `doc/`.

The finalize gate calls started at 18:14, 18:28 and 18:39.
The 18:28 call started two minutes after the docs-only landing,
although the hub's gate config lists `inert_paths: ["*.md", "doc/*"]`.
`lym gate report` shows `tier_runs: 5` and `wall_seconds: 1404.6` for finalize.

In a .NET hub, tier 1 alone takes about ten minutes, so every move of the parent costs a full rerun,
and with several siblings landing close together a task can wait on gate reruns longer than its own work took.

## Expected

1. While a task's Finalize gate runs, the parent branch holds still for it:
   a landing queue, or a hold that lets a sibling land only after the running finalize lands or fails.
2. A parent move that touches only inert paths does not restart the gate.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - dotnet-hub-inert-paths-stale (class consistency, severity MEDIUM, open in rounds 1)
  - expected-item-1-parent-hold-unrecorded (class decision, severity MEDIUM, open in rounds 1)
  - gatecore-exacttreeonly-doc-stale (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-43e16d -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run finalize-gate-reruns-on-move: Expected item 1 is met by the existing parent lock and landing queue, which hold the parent still for the locked Finalize gate. The lock-free pre-verify stays lock-free by design, and its rerun over a non-inert parent move is accepted. No code change.
<!-- /lym:ruling arbiter-r1-43e16d -->
