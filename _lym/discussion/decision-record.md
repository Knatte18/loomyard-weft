## Goal

```markdown
Two Finalize time savings from `docs/research/run-time-savings-study.md`, ranks 2 and 4.
Both change `internal/landingshed`'s Finalize.

## Narrow tiers 1 and 2 to the task diff and its dependents

In the week of 2026-12-05 to 2026-12-11, 511 of 565 Finalize gate calls ran tier 2 over the whole tree, about 40,800 tests, at 2.0 calls a run (183 after a failed call, 101 after a passed one).
Whole-tree tier 2 took a median of 259 s on this machine and 97 s on the farm; the 25 narrowed runs took 127 s and 84 s.
`internal/landingshed/finalize.go:1223-1232` narrows the whole call only when the merge-in brought no parent commits and another key passed the same tree;
with parent commits only tier 0 is narrowed to the task's merge base, and tiers 1 and 2 run whole.

Change: narrow tiers 1 and 2 in Finalize as tier 0 is narrowed, to the packages the task's diff from its merge base changes and their dependents,
keeping the refusals that force a whole run (beam landing, high-risk path, untrusted file), and run the whole tree on a schedule instead.
Saving: about 3.3 minutes a run at last week's host mix, about 0.4 when every tier 2 run reaches the farm; it also shortens the parent lock hold.
Only 25 narrowed tier 2 runs are on record, so the ratio is rough.
If `writer-gate-runs-guards` lands first, fewer second calls remain and the saving sits nearer the low end.
Size: medium.

## Write the change description while Finalize merges and gates

In the same week, Describe ran in 297 of 334 landed darn runs at a median of 69 s (p90 108 s), between the Code-Review segment and Finalize.
Finalize parses the description first (`internal/landingshed/finalize.go:324-407`) but needs it only for the landing commit and the pull request,
while its merge-in, queue entry and pre-verify gate run unlocked for minutes.

Change: start Describe when Finalize starts, and read the description just before the landing commit, before the parent lock is taken;
a failed Describe holds the run there as it does today.
Saving: about 1.0 minute a run.
Size: medium: row order in the darn recipe and Finalize's read of the description.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): Narrow the tiers only; Describe beside Finalize goes back to its own note

Decision: This run narrows Finalize's tiers 1 and 2 to the task diff and its dependents, with the whole tree on a schedule, and keeps the refusals that force a whole run. It does not move Describe: Describe stays a row before PR-Review and Finalize as today. The Describe half returns to the board as its own note.

Rationale: PR-Review builds the pull request's text from the change description, so Describe must finish before it; and a Describe session beside Finalize would race Finalize's merge-in, merge fixer and clean checks in the same worktree. Both need their own design, not a change inside a Finalize producer already over the file-length cap.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
