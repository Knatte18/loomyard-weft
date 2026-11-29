```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. **A `--gate finalize` call takes no carry over inert-only history** (`exactTreeOnly` checked first in `carriesOverInert`). Pinned by `TestGateTest_Scopes/a finalize run reruns over inert-only history and carries only a pass of its own tree`, at `internal/gatecli/scopes_integration_test.go:1319-1328`.
   - The `--all` call writes a whole entry for the parent commit, and the inert commit follows it.
   - Without the guard, the next `f.wantArgs(... "--gate", "finalize" ..., ["./..."])` would see no tier invocation and fail.
   - The scope stays whole because `other/other.go` changed since the merge base (line 1323), so `allScope` does not hide the check.
2. **A `--gate finalize` call still reuses a pass of the exact tree.** Pinned by the same row's `f.wantCarried(t, f.real(t, "--gate", "finalize"))`, at `scopes_integration_test.go:1328`.
3. **Every other key still takes the inert carry.** Pinned by the moved held-tests row, at `scopes_integration_test.go:1174-1178`, which uses `--gate parent-align`. It would fail if the flag were set for every key, or for every non-empty key.
4. **`gateslot.FinalizeGateKey` replaces the `"finalize"` literal in `goReadGates`** (`internal/gateslot/tiers.go:174`). This is a pure rename with the same value and no new behaviour, so it needs no row.
5. **Finalize's gate and the batch gate reuse a pass only on the exact tree** (the claim in doc.go, the summary and `carriesOverInert`'s doc). Not pinned in the order where the entry comes from another key's carry.
   - In that order, a non-finalize call such as `--gate parent-align` runs first on the landing tree and carries over inert history. `recordInertCarried` then writes a whole entry for that tree (`green.go:492-499`).
   - A later `--gate finalize` call on the same tree is carried by `covered` through that entry (`green.go:420-423`), so it reuses a pass no run took on that tree.
   - No row runs this order. The new row runs `--all` on the parent commit, before the inert commit, so no carried entry exists for the tree finalize runs on.

**Findings**

- **MEDIUM** · design · `internal/gatecli/scopes_integration_test.go:1319`
  - The new row does not cover a carried whole entry for the current tree, written by an earlier non-finalize call, being reused by a later `--gate finalize` call.
  - So nothing pins the "exact tree only" claim against `recordInertCarried`'s entries. As the code reads, that order carries finalize from another tree's pass, so a row for it would fail today.
  - The row to add: whole `--all` pass, inert commit, `--gate parent-align` (carried), then `--gate finalize`, which should run `./...`.
  - Evidence: `green.go:420-423` (`covered` returns any whole entry for the tree, carried entries included), `green.go:492-499` (`recordInertCarried` writes `Whole: true` for `g.tree`), `scopes_integration_test.go:1324-1328`.

Tool calls:
1. grep of the `scopesHub` helpers (`newScopesHub`, `writeInert`, `wantArgs`, `real`, `wantCarried`, `commitChange`) and of the `finalize`/`parent-align` uses in `scopes_integration_test.go`. My context held the diff hunk but not the helpers' semantics, which I needed to confirm what the new row asserts.
