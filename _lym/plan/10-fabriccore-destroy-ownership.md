# Card 10 — fabriccore-destroy-ownership

**Create:**
- `internal/fabriccore/ownership.go`
- `internal/fabriccore/ownership_test.go`
- `plan:internal/fabriccore#PathOwnershipFacts` -> `type PathOwnershipFacts struct`
- `plan:internal/fabriccore#PathOwnership` -> `func PathOwnership(f PathOwnershipFacts) (bool, string)`
- `plan:internal/fabriccore#BranchOwnershipFacts` -> `type BranchOwnershipFacts struct`
- `plan:internal/fabriccore#BranchOwnership` -> `func BranchOwnership(f BranchOwnershipFacts) (bool, string)`
- `plan:internal/fabriccore_test#TestPathOwnership` -> `func TestPathOwnership(t *testing.T)`
- `plan:internal/fabriccore_test#TestBranchOwnership` -> `func TestBranchOwnership(t *testing.T)`

**Edit:**
- `internal/fabricengine#resolvePathOwnership`
- `internal/fabricengine#resolveBranchOwnership`
- `internal/fabricengine#resolvePairWarpBranch`
- `internal/fabricengine#resolvePairWeftBranch`
- `internal/fabricengine#resolveManagedBranch`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `9-fabriccore-fold`

**Intent:**
Move `internal/fabricengine/destroygate.go`'s path and branch ownership checks into `internal/fabriccore` (D3), as `PATTERN-fabric-core` requires;
the engine reads the facts and acts on the verdict.

- `PathOwnershipFacts` carries what `resolvePathOwnership` reads: whether the path is a registered worktree of the pair and its side, whether it is tracked, the link state and raw target,
  whether it is the hub's scratch base or the hub's board worktree, and whether it looks like a hub.
  `PathOwnership` returns `(ok, reason)` with each reason `resolvePathOwnership` returns today, in the same order and words.
- `BranchOwnershipFacts` carries the branch name, the pair's slug and sides, the parent branch, the primary weft branch and the weft branches with their worktree paths.
  `BranchOwnership` returns `(ok, reason)` for `resolveBranchOwnership`, `resolvePairWarpBranch`, `resolvePairWeftBranch` and `resolveManagedBranch`, each reason in its words.
- The engine functions keep their signatures, read the facts in the order they read them today and return the core's answer; the destroy gate in `destroy.go` is not touched, so its ratchet entry stays.

`internal/fabriccore/ownership_test.go` (tier0, package `fabriccore_test`) holds `TestPathOwnership` and `TestBranchOwnership`, one table each with literal expected values;
a row asserts the ok flag and that the reason names the refused path or branch, not the whole text.
`TestDestructionGate_RefusesOrActsPerCheck` in `broadguards_test.go` keeps reaching the gate end to end; no engine flow is cut (D1).
When the two new tests take `internal/fabriccore`'s count past its merge-base count (card 9 lowered it by three), run `lym gate baseline raise github.com/Knatte18/loomyard/internal/fabriccore --reason <why>` naming them, and add the line to the figures file (D8).
The two tables add under 0.1 seconds to one tier0 run.

**ImpactSummary:** Five destroy-gate resolvers in fabricengine delegate to two new fabriccore rules with unchanged signatures and reasons; destroy.go and every caller stay as they are.

**Commit:** 10: Move the destroy gate's ownership checks into fabriccore
