```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens.

**Functions and branches traced:**

- **`greenRecord.newestWholeAncestor`, `ranOnTreeOnly` branch** (`internal/gatecli/green.go:323-345`). Correct.
  - With `ranOnTreeOnly=true` and only an entry a carry wrote (`RanOnTree=false`), the entry is skipped and the result is `(zero, false)`.
  - With one entry that ran on its tree (`RanOnTree=true`) and one a carry wrote at a newer descendant commit, the carry-written entry is skipped and the newest entry that ran on its tree is returned. A carry-written entry therefore never hides an older real run.
  - When `isAncestor` fails, it reads as false and the entry is skipped (line 598-601), which costs only a rerun.
  - With `ranOnTreeOnly=false`, behaviour is unchanged from the base.
- **The current tree's own carry-written entry as an "ancestor"** (Commit == HEAD, `isAncestor(HEAD, HEAD)` is true). Correct.
  - For a Finalize call it is skipped by `ranOnTreeOnly`, both in `covered(exactTree)` at line 303 and in `newestWholeAncestor` at line 330. Such an entry cannot be taken by either path.
  - For any other key it was already taken by `covered` before, so nothing changes.
- **`formattedCarries`** copies `RanOnTree` from the entry it copies (line 452-460). Correct. A carry-written entry copied onto a formatted tree stays `RanOnTree=false`, so a Finalize call cannot pick it up through the formatted path. `green_test.go:117` already pins this for `covered`.
- **`greenRun.carriesOverInert`**, with `ExactTreeOnly` dropped from `CarriesOverInert` and `g.exactTreeOnly` now passed as `ranOnTreeOnly` (line 589-607). Correct.
  - With `InertPaths` empty, `CarriesOverInert` is false and nothing is carried.
  - The guard step, the vet step, a run with args and a partial invocation are all still false.
  - When `allInertSince` errors (`impactset.ChangedPaths` failure), it is logged and returns false, which costs a rerun.
  - `ChangedPaths` diffs the base against the worktree (`git diff base` plus untracked files, `impactset/targets.go:128-146`). For an ancestor base on a clean tree this is the exact set of files between that real run's tree and the current tree.
- **Chained inert moves under Finalize.** Correct, and the case the change exists for.
  - Start: M1 has a real run, then M2 is M1 plus a docs commit. The Finalize call on M2 carries from M1, and `recordInertCarried` writes M2 with `RanOnTree=false` (line 616).
  - Then M3 is M2 plus another docs commit. The Finalize call on M3 skips M2 and finds M1. `ChangedPaths(M1)` covers both docs commits, all inert, so the tier is carried.
  - With a source commit anywhere in the chain, `allInertSince(M1)` is false and the tier runs.
  - The base each carry stands on is always a real run, and the diff checked is to that real run's tree.
- **`recordGreen` / `joined` when a carry entry meets a same-key real-run entry** (line 216-236). Correct.
  - A carry entry for the current tree is written only when `covered` found no whole entry for that tree under the same rule. A whole entry that ran on the tree therefore never meets a same-key carry entry that would replace it.
  - This holds for Finalize (`covered(exactTree)` matches an entry that ran on the tree) and for other keys alike.
- **The `scope.go:847-848` call in `diffBaseGroups`**, which passes `false` under `!green.exactTreeOnly`. Correct.
  - For a Finalize call the guard skips the block, so the Finalize diff base is unchanged.
  - For other keys `false` keeps the base behaviour.
  - `newestWholeAncestor` has no other callers besides `green_test.go:439`, which also passes `false`.
- **`gatecore.CarriesOverInert` with `ExactTreeOnly` removed** (`internal/gatecore/green.go:92-97`). Correct. Every remaining condition is unchanged. The exact-tree decision now lives in the lookup rather than in this yes/no gate, and `OpenGreen` still sets `GreenOpening.ExactTreeOnly` (line 63).
- **`TestGreenRunSubtract_InertCarry`**, all four rows traced. The rows match the code.
  - The tier command `go test {args}` holds no targets placeholder, so `HoldsTargets` is false (`gateslot/tiers.go:132`).
  - Tier 1 is not `BilledTier` (3), so `reuses` is true.
  - Row 1 is carried. On the base code `ExactTreeOnly` made `CarriesOverInert` false, so this row fails there and the test pins the fix.
  - Row 2 is not carried, because the entry is skipped by `ranOnTreeOnly`.
  - Row 3 (another key with a carry-written entry) is carried.
  - Row 4 (`main.go`) is not carried, because `allInertSince` is false.
- **Pruning interaction** (`with`, `greenWholeCommitsKept = 20`, line 54/263-290). Not a correctness defect.
  - Carry-written entries take whole-commit slots per fingerprint. After more than 20 inert-only moves without a real run, the base that ran on its tree can be pruned.
  - A Finalize call then finds no base and runs, which is the safe direction.

**Findings:** none. Every traced case gives the intended result, and no error is swallowed in a way that carries a pass unsafely: each failure path falls back to running the tier.

Throwaway repositories created: none.

Tool calls:
1. Read `gateslot.BilledTier` and `HoldsTargets` to confirm the test's tier is reused and holds no targets, and `impactset.ChangedPaths` to confirm the diff base semantics of `allInertSince`. My context held neither definition.
