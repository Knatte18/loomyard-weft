## Goal

```markdown
Imported from [issue #303](https://github.com/Knatte18/loomyard/issues/303).

## What happened

A resumed webster Master started with every batch already recorded `done`, so it forked nothing and read no digest.
The summary contract in `contracts/stencils/webster/webster-template-master.md` asks for each batch's deviations, departures and scope guard result from the digests.
A resumed Master is given no way to read the digests of batches an earlier session recorded:
`lym webster status` reports only that each digest exists.

## Why it is abnormal

The run ends `done` with a `summary.md` that says the batches' deviations, departures, renames and scope guard results are unknown.
That information was recorded and is lost to whatever reads the summary.

## What to do

Give a resumed Master the recorded digests, either rendered into its prompt's progress section or through a `lym webster` verb that prints them,
or have lym write those lists into the summary from the run state.

Provenance: task `kde-window-placement-build`; notes `webster-master.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
