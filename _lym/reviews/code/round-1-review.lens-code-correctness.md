```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Function / branch, the case I ran, and the result**

1. `NewVerifyGate`, darn form, full run passes, `recordsUnrun=true`: the log names line L, `recordUnrunTests(verifyDir, res.Log)` runs and the record holds L. **Correct.** A later full pass whose log names none removes the record. **Correct.**
2. `NewVerifyGate`, `isScoped &amp;&amp; scoped == ""` (a docs-only diff under `darn.tree_scope`): the record is cleared. **Correct**, since that tree holds no Go test.
3. `NewVerifyGate`, `isScoped` with targets: `TreeScopedCommand` appends explicit targets (`internal/loomcore/treescope.go:32-33`). `withGateScope` keeps the targets, so `computeScope` returns `scope{form: scopeTargets}` with no changes read. `unrunEditedTestLines` then returns nil and the pass clears the record. **Wrong**: see F1.
4. `NewVerifyGate`, `StatusSkipped` (same command, same tree): the record is left alone. If another site's pass on that same tree wrote last, the record holds that site's lines for the same tree. **Correct enough**: both describe the tree under review.
5. `NewVerifyGate`, failed tests run alone first: if they still fail, the arrival settles failed and the record is untouched. If they pass, `decided=false` and the full run records. **Correct.**
6. `NewVerifyGate`, `told == ""` in round form: passes without touching the record, so a stale record can stay. This is a warning-only path. **Acceptable.**
7. `recordUnrunTests`, `logPath == ""`: writes no lines and removes the record. **Correct.** If the log read fails, a passing arrival becomes a returned gate error. That is loud, not swallowed. **Correct.**
8. `WriteUnrunTests`, empty lines with no verify dir: `os.Remove` returns a not-exist error, which is ignored. **Correct.** With lines, it runs `MkdirAll` and then writes. **Correct.**
9. `ReadUnrunTests`, no file: returns `""`, which becomes the `none` note. **Correct.** A read error is returned and names the row. **Correct.**
10. `gateslot.UnrunTestLines`, input with CRLF, leading spaces and a duplicated line: trimmed, deduplicated, in log order. **Correct.**
    - `printLine` writes `line+"\n"` with no prefix (`internal/gatecli/tierrun.go:972-978`).
    - The verify log takes the command's output through `runUnderHold`'s single `out` writer (`internal/verifytree/verify.go:577`).
    - So a real `lym gate test --wait --gate &lt;key&gt;` line matches the prefix.
11. `mergedModules`, nil input: returns an empty slice. With two entries for one dir holding overlapping targets, it returns one entry with the targets sorted and compacted. **Correct.**
12. `goPackagesScope`, scope `own` with changed packages and a tier3 test edited in `lib`: the modules become the changed packages and the changes are read. The edited tier is skipped when tier1 is listed, and `unrunEditedTestLines` names TestLate. **Correct.**
13. `goPackagesScope`, scope `own` where `cardChanges` reports false (no parent branch): no edited tier and no lines, so a pass clears the record. **Matches the documented contract.**
14. `goPackagesScope`, scope `own` with every group whole (`fold.Whole`): returns early before the `ownScope` block. A pass names nothing and clears the record, though a changed tier2/3 test stays unrun. **Wrong**: part of F1.
15. `goPackagesScope`, a change matching a `gate.risk.high_paths` path: `ownScope` is false, so there are no lines and no edited tier, and a pass clears the record. **Wrong** against the `doc.go`/`stepsdoc.go` claim that a scope-own key names its unrun changed tests: part of F1.
16. `goPackagesScope`, scope `own` with a whole-green ancestor inside the branch (`diffBaseGroups` at `internal/gatecli/scope.go:893-895` takes `green.wholeBase`): `changed`, and so `sc.modules`, cover only packages changed since that ancestor. A test file changed earlier in a package outside that set is dropped by the `inScope` check in `unrunEditedTestLines`. The next pass rewrites the record without it. **Wrong**: part of F1.
17. `withEditedTiers` under scope `own` (tier1 not listed, test file edited): a share over the edited changed packages with `skip` nil, and a stderr line. **Correct.**
18. `runTest` with the print now unguarded: only the `--card` form and scope `own` set `changesRead` (`scope.go:383` and `scope.go:451` are the only writers). Every other form gets nil lines. **Correct**, and the not-run-tiers line stays card-only, as intended.
19. `reviewRubricNotes` with an empty `env.VerifyDir`: no record is read and the note is `none`. **Correct.** It is re-read every round. **Correct.**
20. `resolveGuardsGate` with `recordsUnrun=false`: the guard pass never touches the record. **Correct.**

**Findings**

- **F1. MEDIUM, design.** Location: `internal/gatecli/scope.go:443-453` (with `internal/loomshed/verifygate.go:236-242`). A verify pass records "no unrun changed test" whenever the call does not take the scope-own path, and fewer tests when the derivation narrows below the merge base. The record is then cleared or shrunk while changed tests stay unrun. The cases:
  - (a) The darn tree-scoped command appends explicit targets, so the call is the targets form. This is live in this hub: `darn.yaml` sets `tree_scope` with `tools: ./tools/...`. Evidence: `internal/loomcore/treescope.go:32-33`, `internal/loomcli/darnwiring.go:139-150`, `scope.go:138-139`.
  - (b) A `gate.risk.high_paths` match makes `ownScope` false (`scope.go:408`).
  - (c) `fold.Whole` returns early (`scope.go:439-441`).
  - (d) A whole-green ancestor base narrows `changed` to packages changed since that ancestor (`scope.go:893-895`), so earlier-changed test files fall outside `scopePackages` (`cardtiers.go:175-176`).

  In each case the review reads `none`, or a partial list, as the latest pass's word. Cases (b) and (c) also contradict `doc.go`'s and `stepsdoc.go`'s statement that a scope-own key names its unrun changed tests.

  Fix: read the scope packages for the unrun lines from the merge-base change (`sc.changed`) rather than the green-narrowed derivation. In a tree-scoped, high-risk or whole call, either name the lines or leave the record untouched rather than clearing it.

No other function or branch I ran gave a wrong result, a swallowed error or an inconsistent state.

Tool calls:
1. `diffBaseGroups`'s green-base lines, the hub's `gate.risk` settings (none set), `printLine`, and `runUnderHold`'s output capture: my context lacked how group bases and the log's stderr capture work.
2. `runUnderHold`'s signature and `greenRun.wholeBase`: needed to confirm the single output writer and the whole-green base rule.

I created no throwaway repository.
