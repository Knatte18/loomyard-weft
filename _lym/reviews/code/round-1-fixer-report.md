---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed wording \"A brief that tells its session to file board notes or issues includes it by name\" still claimed a closed set the orch role contradicts, so the doc comment and the fragment header say \"A brief that carries the rule includes it by name\" instead."
  - id: F3
    disposition: fixed
---

## Changes

- F1, `internal/frictionengine/spec.go`: the `buildReflectionSpec` doc comment names `stencilstore.ReadForEngine`. Commit `bf23b4bef`.
- F2, `contracts/stencils/stencils.go` and `contracts/stencils/loom/loom-fragment-no-record-later.md`: first applied as proposed (commit `656b84418`).
  A self-check fork showed the proposed wording still states a membership the orch role breaks, so a second commit (`d3d75ce44`) words both as "A brief that carries the rule includes it by name".
- F3, `_lym/landing/summary.md`: the "Prompts left out" bullet is replaced as proposed.
  The self-check also found line 5 repeating the F2 overclaim, so it now reads "puts it in the prompts and the board policy that reach agents filing notes or issues".
  `lym loom validate-description` reports `ok: true`.
  The `_lym` record is outside the repository's commits, so F3 has no commit.
- `go vet ./internal/frictionengine ./contracts/stencils` is clean.
  No test was added or changed, so nothing was red-checked.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: summary line 5 repeats the F2 overclaim, below LOW; fixed together with the fix-proposal finding below.
- fix-proposal, LOW: F2's proposed wording is still a closed-set claim the orch role breaks; fixed differently (see F2).
- fix-proposal, LOW: summary line 5 repeats the overclaim; fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
