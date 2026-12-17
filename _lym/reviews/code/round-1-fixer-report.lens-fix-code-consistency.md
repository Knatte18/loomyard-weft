```yaml
lens: fix-code-consistency
outcome: reported
```

Checked whether the change set agrees with its surroundings and covers each finding's set.

Sets left unchecked:
- F4: I did not search for other code that reads a raw `tenting:` value outside `TentingSwitch`, such as the sandbox rule that treats only boolean `true` as most confining.
- `lym batten` land and row commands (`internal/battencli/land.go:259,287`) still inherit the caller's environment. They have no confinement at all, so they fall outside F1's "zero Confinement" set.

Findings:

1. **LOW**: F8, `internal/gitshimcli/doc.go:1` was left unchanged.
   - It still says "the hidden gitshim verb, which the git script of a tented session runs".
   - A session at `shim` runs the same script. This is the F8 defect (the shim tied to tented sessions alone) at a site the review did not list.

2. **LOW**: F1, the gate-call exception in `internal/verifytree/verify.go` (`if !cardverify.IsGateCall(command)`) is not reflected in the rule doc.
   - `pattern/PATTERN-tent-git-writes.md`, section "The shim", says "Gate tiers, `lym gate test` and `lym gate card-verify` children, verify lines and every other code-run confinement run with each shim directory taken off PATH."
   - A verify command or card line that is a single `lym gate test --wait` call now keeps the shim on PATH, by design and with a code comment. The bullet should say its children are stripped, not the call itself.

The other F1 spawn sites agree with the fix. `unusedimports` goes through `sourceformat.Tool`, its build through `gateEnv`, and both `cardverify.Runner` constructors through `runLine`.

Tool calls (no throwaway repositories created):
- grep for wording that ties the shim to a tent or names three states: my context held only the sites the review named.
- grep for the code-run spawn sites: needed to check the F1 set beyond the fixer's survey.
- read `internal/unusedimports/step.go`: a `Confine` caller not in my context.
- grep for its `Build` seam: needed to see which environment its build gets.
- grep of the shim packages, host git policy wording and `TentingChanged` callers: not in my context.
