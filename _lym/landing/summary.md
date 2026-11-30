# darn writer runs its own reported-failure test

A darn writer whose verify gate has a cold fixer asked its parent to run the one test a task's reported failure names.
Where that parent was the orch, which runs no test in its own session,
the asks cost a round trip and the writer then made the run itself.

The writer now makes that run itself, once, on its base, before it diagnoses the failure or edits anything.
It runs it in the foreground through `lym gate test --tier <its tier> <its package>`, narrowed to the named test.
The rules for reading the run's report are unchanged.

The change is to the gated Step 4 list, `darn-fragment-make-change-gated.md`,
with matching comments on `DarnFragmentMakeChangeGated`, `DarnInputs.GateFixed` and `DarnTable`.
A writer without a cold fixer gets the same prompt as before.

## Design decisions

- `tier3` is the exception, because running it is the operator's call.
  For a `tier3` test the writer asks its parent for the operator's leave and waits.
  It makes the run once leave is given; when the parent reports a run's result instead, it treats it as its own run's.
  Without leave or a result, with no parent, or when no strand answers, it diagnoses without the run.
- The same `tier3` rule covers the writer's other single run, for a value or an external tool's behavior that only a test shows.
  Without leave it makes the change without that run.
- The ask before the calls of an entry whose deliverable is gate measurements is unchanged.
- No test covers the new wording, since the fix is static stencil prose.
  Neither `TestDarnSpec` nor `TestWire_DarnRecipe` checks the reported-failure run or its `tier3` exception.
  Their match on the start of the no-gate item is now the shorter prefix ``3. Run no `lym gate test` yourself``,
  because the sentence continues.

## To check by hand

- A concern that tests pin the gated fragment's prose, in `internal/darnengine/spec_test.go`
  and `internal/loomcli/wiring_darn_test.go`:
  the diff adds no assertion on it and only shortens the `gatedNoGateStep` match in each.
  Check that this remaining match is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** darn
