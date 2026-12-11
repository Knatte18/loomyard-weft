---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

F1, fixed as proposed, in commits `74d20cb8b`, `85b0f7fde` and `0824e9307`, applying arbiter ruling arbiter-r1-b36894 choice (b).

- `internal/landingshed/finalize_narrowing.go#narrowedGate`: dropped the `fz.mergedUpToDate` case.
  One condition remains: a merge base was read, the key has scope all and the change trusts narrowing.
  Doc comment and log line reworded to name the tier0 narrowing alone. `mergedUpToDate` stays, read by `finalize_preverify.go`.
- `internal/landingshed/verifygate.go`: deleted `overDiff`, `treePasses`, its closure in `newVerifyGate` and `passedByAnotherCall`.
  `gateCall` takes `tier0Base` as a plain `if`, and its doc line names `tier0Base` alone.
- `internal/verifytree/verify.go` and `doc.go`: deleted `PassesOnTree` and its doc line.
- `internal/gateslot/tiers.go`: deleted `DiffCall`; `DiffFlag` stays for the `--diff` flag of gatecli.
- `internal/landingshed/verifygate_integration_test.go#TestFinalize_NarrowsTheGateToTheDiff`: dropped the record seeding, the `passes` and `noRepo` fields, the `other` and `narrowed` constants and the `treePasses` wiring.
  The up-to-date rows now want `tier0Narrowed` when a merge base is set, scope is all and the change is Go-only, and `own` otherwise.
  Rows that only exercised the record are gone. Test and file doc lines reworded.
- `internal/verifytree/verify_integration_test.go#TestVerify_PerCommandRecord`: dropped both `PassesOnTree` assertions, the `HeadTree` read, the `slices` import and the doc clause.
- Docs reworded to drop the `--diff` landing path: `internal/landingshed/doc.go` (also the bound about trusting the parent's tip, which described that path only), `pattern/PATTERN-gate-slot.md`, `internal/gateslot/template.yaml`, `internal/gatecli/doc.go` (two lines named by the review, plus a twin sentence the proposal fork found).
- `_lym/landing/summary.md`: landingshed bullet, the `PassesOnTree` and `AdoptGateKey` sentences and the Check-by-hand tier 2 line reworded. `lym loom validate-description` answers ok.

Red-check: `TestFinalize_NarrowsTheGateToTheDiff` ran green through `lym gate test --tier 1`, with `TestVerify_PerCommandRecord` beside it (17 passed).
With `gate.tier0Base = ""` set in `narrowedGate`, four rows failed: "an unmoved parent", "a merge that brought parent commits" and both "failed tier0-narrowed gate" rows, each with `verify commands = "echo finalize"; want "echo finalize --tier0-base base-1"`.
The line was restored, and `git diff` showed only the intended hunks.
The rows with `own` wanted, which pass with the narrowing broken, are covered by the other rows failing; `TestVerify_PerCommandRecord` lost assertions only for the deleted function, so it needed no red-check.

`go vet` is clean on `landingshed`, `verifytree`, `gateslot` and `gatecli`. `lym loom lint-comments` is ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, `internal/gatecli/doc.go:274` still named a `--diff` landing gate. Fixed as proposed, in `85b0f7fde` and `0824e9307`.

## Disputed

None.

## Deferred

None.

## Rulings

None reached me this round.
