# Let a run's agent run one named tier3 test where tier3 is not billed

lym took `tier3` for the tier that drives a billed LLM session in every hub,
so a run's agent had to get the operator's leave before running any test there.
In a hub whose `tier3` only holds slow tests, such as a .NET hub, running one of them cost a run tens of minutes of waiting.
The gate did not refuse a call filtered to one test; the rule in the agent's prompt stopped it.

Closes #561

## What changes

A hub can now declare its `tier3` unbilled:

```
lym config gate --set tiers.tier3.billed=false
```

A hub that leaves the key out keeps `tier3` billed, and no other tier may set it.
On a hub that sets it to false:

- A run's agent runs one test of `tier3`, named in full, with no leave asked.
  Its `--tier` or `--upto` call that names no test or several is refused, and the refusal gives the one-test form.
  An orch's and the operator's calls are not refused so.
- Each counter kind has its own one-test form, defined in `internal/gatecli/onetest.go`.
- `tier3` is otherwise an ordinary tier: a green run is carried, it may keep a test cache,
  and `--copies` and `harden-live` may name it.
- The darn writer's prompt, where a separate fixer clears its verify gate, and the gate's own suggested calls
  give the one-test form.
  The run-limits text states the rule, and the card fixer's prompt points to the form in the refusal.

## Design decisions

- A run agent's one-test call with no target, `--base` or `--card` runs as `--all`,
  because the diff scope could leave the named test out and still pass.
- The check reads only the call's words.
  A name that several files, packages or test binaries share counts as one test.
- The tier's command must hold `{args}`, and also `{targets}` under `pytest`.
- A nextest filterset after `--` is now refused when the tier's command holds one too, on any tier,
  since cargo-nextest would run the union of the two.
- The board's warning about calls the gate refuses now keeps quoted values whole.

## To check by hand

- No real `dotnet test`, nextest, pytest or vitest one-test call was run.
- A call accepted as one test may run several, in `internal/gatecli/onetest.go`.
  Confirm against the real runners that no accepted form widens the run.
- A one-test call may run no test and still pass, in `OneTestCall` and `overWholeTier` in `internal/gatecli/onetest.go`.
  Confirm on an unchanged tree that the named test runs.
- The card fixer's prompt, `contracts/stencils/gatefix/gatefix-body-card.md`, also lists re-run calls
  that are refused on an unbilled `tier3`.
  Confirm that its `tier3` instruction covers each of them.
- Confirm that the rule on skipping an already-green tier in `pattern/PATTERN-gate-slot.md`
  matches how an unbilled `tier3` is carried.
- A comment and a printed message in `internal/gateslot/reinterpret.go` still say `harden-live` must name a tier below `tier3`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
