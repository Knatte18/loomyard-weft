# A Weaver batch tests only the packages its cards change

`weaver-batch-tests-own-packages` · Note · enhancement, weaver, gate

## Seen

The bench `docs/research/weaver-bench-revised.md` found test runs a quarter to a third of each Weaver row, whatever the model.
Each batch runs its gate, and a call ending with `--main-packages` also runs the module's main packages,
which the plan-level verify runs again after the last batch.

## Idea

A batch's gate runs only the packages its cards change, and the tests its cards name; the main packages and the wider tiers run once, at the plan-level verify.
Measure test time per batch before and after on one bench run.
