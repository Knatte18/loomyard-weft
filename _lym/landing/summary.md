# Say that the verify fixers are spent when Weaver's verify stops

When the plan-level verify still failed after the last verify fixer, the stop reason opened by saying that Weaver hands the failure to a fixer and runs the verify again.
It also gave a count of re-prompts still to come.
Neither was true: the row had stopped.

The reason now opens with `every verify fixer is spent (<n> ran) and the verify still does not pass`,
then gives the failing identities and the full log's path.

Closes #475

## What changes

- `runplan.RenderVerifyGateFailure` is split out of `RenderVerifyGateFindings` and renders only what failed.
  The text of `RenderVerifyGateFindings` is unchanged, so fixer prompts and Webster's findings read as before.
- `weaverengine`'s `verifyOutcome` carries the failure's report beside the fixer's findings,
  and `finishRun` words the spent-ladder stop from it through the new `spentFixersCause`.
- The ladder test and the verify re-entry test assert the new reason and that it promises no repair.

## Design decisions

- The count is every verify fixer the run has started, over all its calls.
  A first stop on a three-rung ladder says 3, and a re-entry that fails again says 4.
  A fixer that was lost and retried counts too.
- The reason leaves out the failing tests' output and the log tail.
  A stop's cause is clipped in its middle at a fixed length, and long output there could cut away the log's path.
  The output stays in the log and in `verify-gate.yaml`.
- Stops that start no fixer, such as a runner crash or a package over its time budget, keep their own wording.

## Merge danger

**Door:** two-way
**Blast radius:** weaver
