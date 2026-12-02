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

- F1 (`55eb08431`): `mergeCopies` in `internal/gatecli/copies.go` clones `GuardKills` and folds every later copy's kills into the merged record; the doc comment says so.
- F2 (`32c13c0aa`, `2089dd636`): `ProtocolVersion` is 5 in `internal/farmwire/messages.go`.
  Three `internal/farmlisten` tests pinned the literal "protocol 4" in refusal text; they now pin "protocol 5".
  The stale older-farm sentence is gone from the `gateslot.GuardKill` doc comment and from the summary, whose design bullet now cites the bump.
- F3: `_lym/landing/summary.md` says `**Door:** one-way`; `lym loom validate-description` accepts it.
- F4 (`c97cd0d36`): `runFarmAttempt` in `internal/gatecli/farmattempt.go` appends the finished result's guard kills to a no-verdict record.

No test was added or loosened, so no red-check applies.
`lym gate test` over `./internal/gatecli`, `./internal/farmwire`, `./internal/farmlisten` and `./internal/gateslot` passed.

## Self-check

- fix-code-correctness, MEDIUM: three `farmlisten` tests pin protocol 4 — fixed.
- fix-code-correctness, LOW: the no-verdict branch records kills without printing each kill line — deferred, the review did not ask for it and a no-verdict result is not a run whose output a caller reads.
- fix-consistency, MEDIUM: same `farmlisten` literals — duplicate, fixed.
- fix-consistency, LOW: stale older-farm claim in the doc comment and summary — fixed.
- fix-proposal, LOW: same stale claim — duplicate, fixed.
- fix-affected-set, MEDIUM: same `farmlisten` literals — duplicate, fixed.

## Disputed

None.

## Deferred

None of the review's findings.
The LOW self-check item above (no printed kill line in the no-verdict branch) is left as it is: the review did not ask for it and it changes no record.

## Rulings

None.
