```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward: checking that each way forward the fix introduced can be carried out and makes progress.

**MEDIUM: D8's new landingcore raise command is refused as written**

- **Changed text (D8):** "`internal/landingcore` (new) counts 0 at the merge base, so the card that adds its first test raises it with `lym gate baseline raise internal/landingcore --reason &lt;why&gt;`".
- **Problem:** the verb refuses `internal/landingcore`. By the time the card runs the raise, the card has already created that directory, so the verb reads the argument as a path rather than an import path.
- **Evidence:**
  - `internal/gatecli/baselineraise.go:89-93`: `runBaselineRaise` stats `filepath.Join(location.WorktreePath(), pkg)`. When that names a directory, it returns `pathAsPackageRefusal(pkg)`: "is a path, not a package's import path; way forward: name each package by its import path".
  - The verb's help says it takes each package "named as go test -json names it". That form is `github.com/Knatte18/loomyard/internal/landingcore`.
- **Effect:** the card loses a turn to the refusal before it can reach the raise.
- **Fix:** name the package by its import path in that sentence.

The other ways forward hold:
- With `VerifyCommand` nil, `checkResult` returns at `!ok` (`verifygate.go:348-351`), so the landing goes on with no gate run.
- `NewFinalize` does not require `VerifyCommand`, `LandLocally` or the owner seams (`finalize.go:136-151`).
- With `LandLocally` nil, `pushParent` takes `!handOff.ledger` and runs `pushRecords`, which does nothing when `CommitStatus` is nil.
- With `OwnedElsewhere` nil, `handedOverStop` returns nil. With `ParentOwner` nil, `parent.Here` stays true.
- D4's move of the `fakeSubstrates` close order into a D3 order row has somewhere to land: D3's pairteardown bullet already turns `Teardown`'s order into rows.

No throwaway repositories created.

Tool calls:
1. Read `verifygate.go:340-365`, `NewFinalize`'s nil checks and `lym gate baseline raise --help`, to see whether the nil-gate path and the raise command can be carried out. My context had only `gateCall`, not its caller or the verb.
2. Grepped `internal/gatecli` for the raise implementation, to find how the verb validates a package name. My context lacked that code.
3. Read `internal/gatecli/baselineraise.go:40-100`, to confirm the path-as-package refusal condition.
