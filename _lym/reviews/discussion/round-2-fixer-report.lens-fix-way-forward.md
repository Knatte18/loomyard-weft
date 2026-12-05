```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every way forward, refusal, step or test the round-2 fix added can be carried out and makes progress.

1. **MEDIUM**: the shell guard's new import contradicts the D5 acceptance criterion.
   - **Changed text:** D3's added sentence ("The shell guard does so through a new admission of `internal/langtable` (new) in its PATTERN-leaf-packages entry…"), the new Constraints bullet and the new `## PATTERN changes` bullet for `PATTERN-leaf-packages`.
   - **Summary:** The step the fix adds cannot be carried out while the D5 acceptance criterion stays as worded. Importing `internal/langtable` from `internal/shellguard` breaks the shell guard's import-allowlist test, and the record names no change to that test.
   - **Evidence:**
     - `internal/shellguard/rows_test.go:27` runs `scankit.AssertImportAllowlist(t, "internal/shellguard", allowedImports...)`. That test fails until `allowedImports` gains `internal/langtable`.
     - D5's acceptance criterion reads: "the existing tests of the gate, farm, plan, landing and shell guard packages pass with their expectations unchanged, bar the constructors and lookups they reach the table through". An import allowlist is neither a constructor nor a lookup, so the criterion forbids the one test change the new admission needs.
   - **Way forward:** add to that criterion's exception the shell guard's import allowlist in `internal/shellguard/rows_test.go`, widened to `internal/langtable` as the PATTERN-leaf-packages change states.

No other finding. The widened Go kinds and D6's new sentence leave the scan reachable. Every non-test file that holds a whole literal is a named kind implementation, a Scope site with a D5 reading, or exempt tooling:
- `reviewclass.go`, `validate.go` and `languagemismatch.go` are plan language checks.
- `only.go` holds the gate extras markers.
- `redfirst.go` and `redfirstdotnet.go` are red-first kinds.
- `dotnetscope.go` is a scope kind.
- `farmwire/dependency.go` and `farmlisten/dependencies.go` are the dependency kind.

I created no throwaway repositories.

Tool calls:
- A grep for the shell guard's import-allowlist test and the leaf enforcement scans. My context did not show how PATTERN-leaf-packages is enforced for `internal/shellguard`.
