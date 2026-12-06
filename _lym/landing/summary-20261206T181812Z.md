# Tell a gated writer on a hub with no test tier that no test run exists

On a hub that declares no test tier, every `lym gate test --gate <key>` call runs the key's lints alone.
The gated writer's Step 4 list still offered it one measuring run of a test class through `lym gate test --gate darn-write -- <args>`.
That call ran no test and reported success, so a writer could ship test expectations nothing ever ran, derived only from reading the tool's files.

## What changes

- `gateslot.Config.MeasureCall` returns `""` for a hub that declares no tier, since no call there runs a test class.
  Its refusals are unchanged, so an undeclared key or a tier set with no tier0 still fails.
- `darnengine.DarnTable` no longer refuses a gate-fixed writer with an empty `MeasureCall`:
  empty is now the input a hub with no tier gives.
- The gated Step 4 fragment, `contracts/stencils/darn/darn-fragment-make-change-gated.md`, branches on `measure_call`.
  With a call, item 3 reads as before.
  With none, item 3 says the hub declares no test tier, so neither of the writer's test runs exists and the verify gate runs no test either.
  It has the writer derive the value or fact from the tool's own files, and name each value or expectation no test run confirmed in the change description's design decisions, with the file it came from.
  The two lines that apply on every hub, never learning a tool's behaviour from shell processes and never running a raw test command, now sit before the branch.

## Design decisions

- The allowance is reworded rather than given a fallback tier: a hub with no tier has no tier to fall back to, and its verify gate runs no test either, so the honest instruction is that no run exists and the unconfirmed values must be named for review.
- `lym gate test --gate darn-write -- <args>` is not made to refuse on a hub with no tier.
  The gated writer is no longer told to make that call there, and the same key's lint-only run is what the verify gate relies on for such a hub, so a refusal would need to tell the selecting args apart from a plain gate run; that optional refusal is left out of this change.

## Tests

- `TestConfig_TierUse/MeasureCall` (`internal/gateslot`): the row for a hub that declares no tier now expects no call.
- `TestDarnSpec` (`internal/darnengine`): a new row renders a gate-fixed writer with no measuring call and checks the no-tier wording is present and the measuring-call wording and `IsTestProject` lines are absent; the existing gate-fixed row checks the no-tier wording is absent.
- `TestDarnSpec_Refusals`: the row refusing an empty `MeasureCall` for a gate-fixed writer is dropped, since that input is now valid.
- The stencil marker table records that the gated fragment has no top-level marker, `measure_call` now sitting inside the branch.

## Merge danger

**Door:** two-way
**Blast radius:** darn
