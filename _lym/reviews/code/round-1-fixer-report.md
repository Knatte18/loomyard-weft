---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1 (`61a9e042f`, `2d7b6ed0e`): `contracts/specs/raddle-proposal-spec.md` defines a part's `cost_line` as what the figure rests on and why the part's split stands.
  The self-check's proposal fork found the worked example at line 168 broke that rule, so the example now also says why the split stands.
- F2 (`0a39104f5`): in `TestCheck`, `SettledRiskCarriedByAPartToo` and `SettledRiskListingATaskItDoesNotName` are one row, `SettledRiskCarriedByAPartAndListingATaskItDoesNotName`, wanting two `risk-settled-invalid` findings.
  `SettledRiskWithNoLandedTask` and `SettledRiskThatIsNoRecordBullet` are dropped.
  The three other settled-risk rows stay.
- F3 (`dc2e62845`): the `code-tests` entry of `wantSentences` keeps only "Your list: per critical behaviour, the test that pins it, or none."
- F4 (not committed, since it lies under `_lym`): `_lym/landing/summary.md` names `loom` as the blast radius, and its Tests paragraph lists the rows that remain.
  `lym loom validate-description` answered `ok: true`.

Red-check of F2's merged row, `TestCheck/SettledRiskCarriedByAPartAndListingATaskItDoesNotName`, through `lym gate test --tier 0 ./internal/raddleparser`:
- With the carried-by-a-part condition in `settledRisks` (`check.go`) set to `false &&`, it failed: `findings = [risk-settled-invalid]; want [risk-settled-invalid risk-settled-invalid]`.
- With the landed-not-named condition set to `false &&`, it failed the same way.
- Both breaks were restored, and `git diff` was empty afterwards.

F3 only drops an assertion on static lens text, so it has no red-check.
The `internal/raddleparser` and `internal/lenses` packages pass under `lym gate test`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW: the spec's worked `cost_line` example contradicted the new definition; fixed as proposed in `2d7b6ed0e`.
- fix-proposal: no other findings.
- fix-affected-set: no findings; it left F2 and F4 unchecked.

## Disputed

None.

## Deferred

None.

## Rulings

None.
