```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran one concrete case through each function and branch the diff adds or changes.

**Per function and branch: the case I ran, and whether it is correct**

- **`flagShapeRefusal`, `--tier0-base` without `--gate`**: `test --tier0-base main` returns the no-key refusal. Correct.
- **`flagShapeRefusal`, `--tier0-base` beside `--diff`**: returns the keep-one refusal before the hub resolves. Correct.
- **`flagShapeRefusal`, empty value**: `--tier0-base ""` reads as unset and is not refused. Correct, harmless.
- **`gateKeyRefusal`, `--tier0-base` beside a key of scope diff**: refused with a way forward. Correct.
- **`withGateScope` with `tier0Base` set and `diff` false**: `request.all` is true, so `computeScope` takes the `request.all` branch. Correct.
- **`computeScope`, `request.all` with `tier0Base`, when `allScope` finds everything inert since the parent merge base**: `whole.whole` is false, so it returns the empty `allScope` result. Correct.
- **`computeScope`, `request.all` with `tier0Base`, when not inert**: goes on to `tier0BaseScope`. Correct.
- **`computeScope`, explicit targets plus `tier0Base`**: the targets branch wins and `--tier0-base` is ignored without any notice. The outcome runs the targets, but see finding 1.
- **`tier0BaseScope` under scoper `none` or `dotnet`**: returns whole with form `all`. Correct.
- **`tier0BaseScope` when tier1 covers tier0**: `keptTiers` drops 0 and the result is whole. Correct, and the summary states this.
- **`tier0BaseScope` with an inert-only diff from the base**: tier0's share is zero, so its runs make no invocation and print "scope empty". tier1 and tier2 run whole. The guard step scans with `guards` nil, so the tier0 guard group runs because `ranWhole(0)` is false. Correct.
- **`tier0BaseScope` with an empty diff**: `allInertSince` returns false. `DeriveTargets` then returns no modules and not `Whole`, so tier0 runs nothing. Correct.
- **`tier0BaseScope` when the base is not an ancestor, or `go list` fails**: `targets.Whole` is set, the fallback is printed and every tier runs whole. Correct.
- **`tier0BaseScope` when `DeriveTargets` errors**: a guard-scan error gets the refusal with file and line, and any other error gets a refusal with a way forward. This matches the computed path. Correct.
- **`tier0BaseScope` with a normal narrowed share**: share modules and the watch skip are set. Tiers other than 0 get `{whole: true}`, form is `base`, and `guardStep` with `guardDir` set to tier0's directory. `guardScanDir` returns `sc.guardDir` and `scanGuards` runs with `listedPackages` nil, which is the same as the computed path's `anyWhole` case. Correct.
- **Green and carry under form `base`**: tier1 runs whole through `scopeInvocations` (`sc.whole`), and `recordPass` judges a whole entry by coverage, not by form. tier0 records package entries only. So a narrowed tier0 is never recorded as whole-green. Correct.
- **`testRequest.words` with `tier0Base` "abc"**: produces `--tier0-base=abc`. Correct.
- **`Tier0BaseCall("lym gate test --wait --gate finalize", sha)`**: the flag is appended last. A rendered `GateCall` carries no `--`. Correct.
- **`gateCall`**: with `overDiff` the result is the `DiffCall` form, with `tier0Base` the `Tier0BaseCall` form, and with neither the call unchanged. The two are mutually exclusive because `gateAndFix`'s switch sets one or the other. Correct.
- **`passedByAnotherCall`, prefix test**:
  - `own + " --tier0-base X"` and `own + " --diff"` are both excluded.
  - Another key's call (`--gate darn-write`) counts.
  - `own + " ./pkg"` is now excluded, which is stricter than before.
  - For a darn tree-scoped `own` (call plus targets), the bare key call still counts as another pass. That behaviour is unchanged.
  - Correct.
- **`gateAndFix`, up-to-date merge**: the previous `--diff` logic is unchanged. Correct.
- **`gateAndFix`, merge brought commits, `mergeInBase` set, key scope `all`**: the copy `gate.tier0Base` is set, while `fz.gate` stays clean. Correct.
- **`gateAndFix`, merge brought commits, `MergeBase` not wired (`mergeInBase` "")**: falls back to the whole call. Correct.
- **`gateAndFix`, merge brought commits, key scope `diff`**: `keyRunsWhole` returns false, so the call runs as it is. Correct.
- **`gateAndFix`, failed narrowed gate**: `runFixer` uses `fz.gate`, whose verify is the whole `own` call. Correct.
- **`gateAndFix`, flaky rerun inside `check`**: reruns the same narrowed command on the same head. Correct.
- **`gateAndFix`, retry loop second pass when the parent moved again**: `before.taskBase` is the tip merged on pass one. The diff from it holds the run's change plus the parent commits since. That base is an ancestor of the new HEAD. Correct.
- **`gateAndFix`, second pass whose merge is up to date**: `mergedUpToDate` wins. Correct.
- **Resumed process whose earlier process merged new commits and then crashed or failed**: the merge-in is now up to date, so the call is whole unless another call passed the tree. The narrowed pass recorded by the earlier process is excluded by the prefix test. Correct and conservative.
- **`mergeParent` with a non-empty tip (lock path at line 474, batch `failAsCulprit`)**: `taskBase` is the merge base of the pre-merge task with the parent branch, so it is an ancestor of the merged HEAD. In `failAsCulprit` it is set without being read, and the next `mergeParent` overwrites it. Correct.
- **`mergeParent` failure paths**: an error from `readMergeBefore` or the resolver, or a stuck merge, returns before the assignment. `gateAndFix` is never reached with a stale value, because `mergeAndGate` returns early. Correct.

**Findings**

1. **LOW, design**, `internal/landingshed/finalize.go:1324`: a darn Finalize's tree-scoped call gets `--tier0-base` appended, and gatecli then ignores it silently.
   - Evidence: `internal/loomcli/darnwiring.go:133` renders `keyCall + " " + targets`. `internal/gatecli/scope.go:196-197` takes the explicit-targets branch before the `request.all` and `tier0Base` branch, and nothing in `flagShapeRefusal` or `gateKeyRefusal` refuses `--tier0-base` beside targets.
   - Effect: the logger line at `finalize.go:1326` claims tier0 runs over the diff from the fork point while every tier runs over the touched trees' targets. The verified-tree record also holds a command with a flag that did nothing.
   - The result stays correct, but the log and record misstate it. Either skip the narrowing when the call already carries targets, or refuse `--tier0-base` beside explicit targets.

No other wrong result, swallowed error or inconsistent failure state was found in the changed code.

Tool calls:
- `guardScanDir`, `scanGuards`, `gateCallSource` and `GateCall`: to confirm the guard step keeps `tier0BaseScope`'s `guardDir`, and whether a rendered call can carry `--`. My context did not include those definitions.
- `darnwiring.go:120-160`: to see how the darn tree-scoped command is assembled. The manifest only covered its doc comment.
