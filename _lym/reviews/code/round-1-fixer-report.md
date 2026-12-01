---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

F1 is a `decision`-class finding held by the parent and is left out.

## Changes

Each fix is its own commit, except F2 and F8, which share `internal/gatecli/scope.go`.

- F2, F8: `computeScope` prints the scope-own line once, from the narrowed branch, and the derive error now says "the scope of the diff".
  The other "impacted set" error, in the `--tier0-base` path, stays: it always derives the impacted set.
- F3: `TestMoveWriterKeysToOwnScope` row `DiffEntriesMoveKeepingTheirOtherValues` also decodes the rewritten bytes and checks that `darn-write` still holds `reports`.
- F4: the scope-own subtest also calls `--gate darn-write --card 1` and expects the same invocations and a computed scope form.
- F5: new `TestLookup_GateCarriesTheOwnScopeReinterpretationAfterTheRetiredCopiesOne` pins the gate module's reinterpretation IDs in order.
- F6: the `--copies` refusal names "scope diff, own or all"; `copies_test.go`'s expected substring follows.
- F7: `docs/dotnet-hub.md` gives `darn-write` and `code-burler-fix` scope `own` and states that the dotnet scoper runs `own` as `diff`.
- F9: the `Targets` doc names both target sets.

Gate: `lym gate test` on `./internal/gateslot`, `./internal/configreg`, `./internal/gatecli` and `./internal/impactset` passed at tier 0.
The scope-own integration subtest, a tier 1 test, passed through `lym gate test --tier 1`.

Not red-checked: the tests F3, F4 and F5 changed or added were not shown to fail with the code they cover broken; none of the breaks was run this round.

## Self-check

- fix-code-correctness: no findings. It noted F3's failure with a dropped key as unverified, matching the not-red-checked note above.
- fix-consistency: no findings.
- fix-proposal: no findings. Its F4 caveat, that the integration file might not have run, is cleared by the tier 1 run above.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
