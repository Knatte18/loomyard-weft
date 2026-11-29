# Darn writer runs a reported failure's test itself

The gated Step 4 list of the darn writer prompt (`contracts/stencils/darn/darn-fragment-make-change-gated.md`) told a writer whose task starts from a reported test failure to ask its parent to run that test once on the writer's base.
The parent that spawns a darn writer is an orchestrating session that runs no tests, so every such ask cost a round trip and ended with the writer running the call anyway.

Step 4's first item now has the writer run the named test once on its base itself, before it diagnoses anything,
through the tier-named call `lym gate test --tier <its tier> <its package> -- <selector>` in the foreground.
What the writer does with the result is unchanged: a test that ran and passed means landed work overtook the entry, and Step 3 settles it;
a test the report does not show ran is diagnosed as usual.
Step 3's "run no gate yourself" rule now counts that run as an exception beside the single measuring run of one test class.

## Design decisions

- The run uses the `--tier` form rather than the hub's measuring call.
  The reported failure names its own tier, and the `--tier` form holds no test back,
  while the measuring call runs one gate key's tiers and can skip a test another key's marker holds.
- The measurement calls of an entry whose deliverable is gate measurements still need the parent's approval first; only the reported-failure run changed.
- The doc comments of `DarnFragmentMakeChangeGated`, `DarnInputs.GateFixed` and `DarnTable` now name both writer-owned runs and drop the ask.

## Tests

`TestDarnSpec`'s gate-fixed row now requires the prompt to tell the writer to run the reported failure's test itself,
and requires it no longer to tell the writer to ask its parent for that run.
Both assertions fail on the previous fragment.

## Merge danger

**Door:** two-way
**Blast radius:** darn
