```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F11 change set.

Findings whose set I left unchecked: none. F11 is the only fixer-owned finding. Every site its `fix` key names is changed, and I searched `internal`, `docs` and `contracts` for other claims about Finalize reuse and found none left stale.

**MEDIUM**: `internal/gatecli/doc.go:324`, "No landing gate or landing batch's chain commit stands on a pass of a tree that differs by more than formatting."
- **Summary:** the rewrite widened the old subject, "the gate that lands a change", to every landing gate, and the code holds the limit only for `gateslot.FinalizeGateKey`.
- **Evidence:** `openGreen` sets exact-tree only for `FinalizeKey: gate == gateslot.FinalizeGateKey` (`internal/gatecli/green.go`), so any other key takes the inert carry.
- The same section's Bound line says "a Finalize row whose `gate_key` names another key takes the carry of that key".
- The same doc uses "landing gate" for calls beyond that key's guarantee (`doc.go:66`, `doc.go:243`). `doc.go:272` names `parent-align` beside `finalize` among the landing-side gates, and I infer that `parent-align` takes the inert carry.
- **Change:** restore the narrower subject, for example "So the gate that lands a change, or a landing batch's chain commit, never stands on a pass of a tree that differs from its own by more than formatting."

No throwaway repositories created.

Tool calls:
1. grep over `internal`, `docs` and `contracts` for other Finalize, carry and reuse claims: my context's search used narrower phrases.
2. `sed` of `internal/sourceformat/doc.go` and the edited `internal/gatecli/doc.go` paragraph: the first was not in context, and I wanted the second's final text with line numbers.
3. grep of `FinalizeGateKey`'s definition and the gate template: neither was in context.
