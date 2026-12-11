## Goal

```markdown
## Seen

The ts-farm-node-toolchain trial ran a TypeScript hub's vitest tier on the farm,
but the farm already held Node v22.24.0, so the listener never sent a node-dist toolchain:
no "farmlisten: sending a farm this machine's toolchain distribution" line.
The arbiter of that run accepted the gap (F1, round 1, Code-Bouncer).

## Trial

Show that a gate call whose Node version the farm lacks sends that Node distribution to the farm, and that the tier then passes there.

- Input: one TypeScript sandbox repository with a vitest tier, the one the ts-farm-node-toolchain trial used.
- The caller's PATH names one Node version the farm's toolchain store does not hold,
  a release tarball from nodejs.org unpacked under the task worktree's `.scratch/`.
  Nothing is removed from the farm's store, and nothing outside the worktree is installed.
- Runs: one `lym gate test` of the vitest tier routed to the farm, and at most one repeat if the first fails for a reason outside the send.
- Who runs it: the writer, from its pane, in the task worktree.
  The writer may unpack the tarball into `.scratch/` and put its `bin` first on PATH for that gate call only;
  every other rule and shell guard of the writer's stays.
- Report: `docs/research/ts-farm-node-dist-send.md`, with the farmlisten lines, the Node version sent, and the tier result.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - report-listener-reads-toolchain-once (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
