```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with a concrete input.

**What I ran, branch by branch**

- `impactedFor`, `changedOnly=true`, changed `internal/a/a.go`: returns {a}, no fallback. Correct.
- `impactedFor`, `changedOnly=true`, empty change list or Markdown only: empty set, no fallback. `targetsFor` then sends every guard to Guards, the same as the impacted path. Correct.
- `impactedFor`, `changedOnly=true`, `go.mod` among the changes: Whole fallback before the `changedOnly` check. Correct.
- `impactedFor`, `changedOnly=true`, an unmapped path (a deleted package dir, a non-md file outside every package): Whole fallback, same as before. Correct.
- `impactedFor`, `changedOnly=true`, `cmd/lym/main.go`: the set is {cmd/lym} alone. `impactedSet` is skipped, so no binary-building packages join. `BinaryTests` is still filled from `addBinaryBuildingTests(map{})`. Correct and documented.
- `targetsFor` with `changedOnly`, a guard in changed `a` and a guard in dependent `b`: a's guard goes to InsideGuards, b's to Guards. So the guard step runs b's guard by name, and `skippedInside` keeps a's guard when its tier is not run. Correct.
- `deriveTargetSet` failure paths (no go.mod, empty base, non-ancestor base, git error, `go list` error, cancelled ctx, guard scan error) are unchanged and shared by both entry points. Correct.
- `withGateScope`, own key, `--card` ids passed: cards are dropped and the call takes the computed form. Correct.
- `withGateScope`, own key with explicit targets: returns early, targets replace the scope. Correct.
- `gateKeyRefusal`, own key with `--diff` or `--tier0-base`: refused, because the scope is not all. Correct.
- `computeScope`, own key, go scoper, one merge-base group, lib changed: derive is `DeriveChangedTargets`, the share is `./lib`, and the guard step gets `./guardpkg` and `./user`. Correct.
- `computeScope`, own key under the none or dotnet scoper: returns before the derive switch, so it behaves as diff and prints no own line. Correct, as documented.
- `computeScope`, own key with every tier whole (no parent branch, so `groups` is empty) or a Whole fallback: the line "runs the changed packages alone" is printed first, then the call runs whole. The stderr is misleading; see finding 1.
- `computeScope`, own key, derive error: the message says "cannot derive the impacted set", which misnames what it derived. See finding 2.
- `computeScope`, own key with an inert-only group, or a mix of whole and narrowed tiers: same as diff, with guards left to the module scan. Correct.
- Green record after an own-scope pass (`green.go:561-600`): the pass is recorded by package. It is marked Whole only when the packages plus carried ones cover `all_targets`. So a later diff-scope call on the same tree carries only lib and still runs the dependents. Correct.
- `decodeGates`, scope own on any key: accepted. Unknown scope: refused with a list that now includes own. Correct.
- `MoveWriterKeysToOwnScope`:
  - Hub file shape (flow entry `{tiers: [0, 1], scope: diff, reports: []}`): scope becomes own, tiers and reports are kept, and the `slots` line comment survives the yaml.v3 round trip. Correct.
  - Second run: scope is already own, so the file comes back unchanged. Idempotent.
  - Empty file: Kind 0, returned unchanged.
  - No `gates`, a non-mapping entry, or no scope node: unchanged.
  - Quoted `"diff"`: rewritten, keeping its quote style.
  - Parse error: wrapped and returned.
  - Encode error: wrapped, and rewrote is discarded.
  - All correct.
- `configreg`: the new reinterpretation is appended after the retire one, both independent rewrites of the file. Correct.

**Findings**

1. LOW, design, `internal/gatecli/scope.go:317-320`. The own-scope line "--gate %s has scope own, so it runs the changed packages alone" prints unconditionally before derivation. It also prints when every tier ends up whole: no parent branch gives empty `groups` and all `wholeTiers`, or `DeriveChangedTargets` falls back to Whole. The stderr then claims a narrowing the call does not perform, followed by a "falls back to whole" or whole run. Evidence: scope.go:315-320 prints before the loop at 325-358, and `diffBaseGroups` returns all `wholeTiers` when `parentMerge` fails (scope.go:655-660).

2. NIT, design, `internal/gatecli/scope.go:340`. Under an own key the derive error reads "cannot derive the impacted set of the diff from %s". The call derived the changed packages alone, not the impacted set, so the reported operation is misnamed. Evidence: scope.go:316-318 and 335-340.

No other defects. The rewrite reformats the whole hub file at indent 2, but `RetireHardenLiveCopies` already does the same (`reinterpret.go:65-72`), so it is not a new defect.

Tool calls:
1. `grep internal/gatecli/green*.go`: the green entry fields, to check whether a narrowed own-scope pass could be carried as whole by a later diff-scope call. The manifest did not cover the green record.
2. `sed -n 560,600p internal/gatecli/green.go`: `recordPass`, how a pass is recorded Whole or by package. Same reason.
