```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the board entry, which the decision record holds.

**Per change: the decision it traces to**
- **C1, timeout counts only awake time.** Hunks: `internal/gatecli/tierrun.go` (`withTimeoutMin`, `elapsedSinceNow`), the timeout paragraph in `internal/gatecli/doc.go`, and the `TestWithTimeoutMin` rows in `internal/gatecli/tierrun_test.go`. Traces to G1. The build and copies-prebuild bounds call the same function, so they change with it and need no hunk of their own.
- **C2, explicit targets narrow a marked key's call.** Hunks: `only.go` (`markedScope` narrowing, the new refusal, `markedInTargets`, `targetNamesDir`), `scope.go` (`isMarkedCall` and the comments on `withGateScope` and `computeScope`), the doc.go hunks at lines 37 and 288, the long help in `cli.go`, and the marked-key subtest in `scopes_integration_test.go`. Traces to G2a: it takes the "run the tests marked for K in those packages under their files' tiers" branch. The refusal for targets that name no marked package names the `--tier` form.
- **C3, `--copies` refused beside a marked key.** Hunks: `run.go` `gateKeyRefusal` and the `KeyOfScopeMarkedIsRefused` row in `copies_test.go`. No goal point asks for this, but C2 forces it. `isMarkedCall` now holds with targets present, and the marked scope makes no listed invocation (`tiers.go:291`). Without the refusal, `--copies` would copy an empty run. So this is a forced edit, not unrequested scope.
- **C4, darn stencil step.** Hunk: `contracts/stencils/darn/darn-fragment-make-change-gated.md`. Traces to G2c. It names `lym gate test --tier &lt;its tier&gt; &lt;its package&gt; -- -run '^&lt;its name&gt;$'` with no `--gate`. It also covers a test of a tier the key does not run, which stays inside the goal point's intent ("such as naming `--tier` … with no `--gate`").

**Per decision: the changes that build it**
- **G1**, "Exclude suspended time from the tier timeout, or detect a suspend and rerun": built by C1, which takes the exclude branch.
- **G2a**, "With `--gate K` and explicit targets, run the tests marked for K in those packages under their files' tiers, or refuse": built by C2.
- **G2b**, "At least, say on stderr that a test marked for the key belongs to a tier this call does not run": this is the minimum the entry accepts if G2a is not met. C2 meets G2a: the marked tests of a named package now run under their files' tiers, so no such test is left to warn about. No change is owed.
- **G2c**, "Give the darn writer's measuring call a stated way to reach a test held by another key's marker": built by C4.
- **Added after Discussion entries**: the record has none.

**Findings**

None. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none; the inherited context held everything this lens needed.
