---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed `carried_from` mark was not used. A carried entry written before this change has no mark, so Finalize would still reuse it. The record instead marks a pass run on its tree as `ran_on_tree` (set in recordPass), and an exact-tree call counts only marked entries."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- **F1** (`internal/gatecli/green.go`): `greenEntry` has a `RanOnTree` field that only `recordPass` sets.
  `covered` takes an `exactTree` flag that skips entries without it.
  `with` keeps a package pass run on the tree beside a same-key whole entry no run on the tree passed;
  without this a narrowed Finalize pass would be discarded.
  The `# Inert paths` section of `doc.go` and the doc comments state the rule.
  - The proposed `CarriedFrom` field and `inertCarry.commit` are not in the code, for the reason above.
  - The finalize row of `TestGateTest_Scopes` was extended with the `--gate parent-align` step instead of adding a second row for the same behaviour.
  - `TestGreenRecord` gained a case for the exact-tree lookup and the kept packages.
- **F2** (`internal/gatecli/scope.go`): `diffBaseGroups` takes no green-ancestor base for an exact-tree call.
  `computeScope`, `diffBaseGroups` and the `# Scoper` section of `doc.go` say so.
  `TestGateTest_Scopes` gained a row for a `finalize` key of scope `diff`.
  The fact the `fix` named as unverified: the file writes gate keys through the mutate callback of `writeInert` and `scopesConfigWith`, which the row uses.
- **F3** (`docs/dotnet-hub.md`): added the proposed line, and corrected the paragraph under `## Gate keys`.
- `_lym/landing/summary.md` describes the new field, the diff base and the tests; `lym loom validate-description` passes.

- **Gate repair** (`internal/gatecli/green.go`): the `exactTreeOnly` field comment wrapped mid-sentence and is now one sentence per line.
  The change is to that comment alone.

`lym gate test --tier 0` and `--tier 1` over `./internal/gatecli` passed after the last change to code behaviour.
After the comment repair only `go vet ./internal/gatecli` was run.

Commits: one for F1 and F2 (shared files), one for F3, one each for the self-check changes under F1 and F3,
then one for the comment repair.

## Self-check

- fix-code-correctness, LOW (carried entries written before the change have no mark): fixed with own change, the positive `ran_on_tree` mark in place of `carried_from`.
- fix-consistency, LOW (`greenEntry` type and `Tree`/`Commit` comments say every entry passed on its tree): fixed as proposed.
- fix-consistency, LOW (`docs/dotnet-hub.md` promises Finalize carries when no commit landed): fixed.
- fix-consistency, uncounted wording point (`computeScope` comment sentence order): fixed.
- fix-affected-set, LOW (same `docs/dotnet-hub.md` paragraph): fixed, same change.
- fix-proposal, LOW (same `docs/dotnet-hub.md` paragraph): fixed, same change.

All four forks returned a report.
The `ran_on_tree` change came out of the self-check, so no fork reviewed it.

## Disputed

## Deferred

## Rulings
