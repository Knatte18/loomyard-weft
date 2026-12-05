No findings.

- `doc.go:243`: the reworded sentence matches the `tier0` paragraph at lines 245-248. No other file repeats the old sentence.
- `preflightGate(location)`: the only call site is `wiring.go:969`. The signature, doc comment and imports agree. The `PreflightGate` field in `shedrecipe/recipe.go:89`, the forwarding in `entries_simple.go:27`, `envkit.go:77` and `wiring_test.go:652-663` use only `PreflightGate`.
- `summary.md:29`: the new reason reads consistently with the neighbouring bullets; the validator reported ok.

No throwaway repositories created.

Tool calls (1):
1. A grep across `.go` and `.md` files for `preflightGate`/`PreflightGate`, config-dirs wording in `summary.md`, and the old role-clause sentence; the context lacked the twins of the changed text.
