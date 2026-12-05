```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code (`farmLanguage`, `Parse`'s second-document check, the new `FarmLanguage` fact and the edited tests).

No findings.

Cases I ran by hand:

- **`farmLanguage(cfg)`:**
  - An empty `Scoper` gives Go, as before.
  - `go` and `none` give "go", `dotnet` gives "dotnet" and `python` gives "". An unknown name gives the zero row, so "", as the old map miss did.
  - A config built in code with a scoper but no `Languages` now gives "" where the old map gave Go. The tests that reach it carry `Languages`, and the gate run over `internal/langtable`, `internal/gatecli` and `internal/gateslot` passed (1361 passed, 0 failed). A loaded config always carries the table.
- **`Parse` second decode:**
  - A one-document file gives `io.EOF` on the second call, so it passes.
  - An empty file gives `io.EOF` twice, so the existing "no row" path is unchanged.
  - A `---` second document that decodes, or fails (unknown field or syntax), gives a non-EOF error and the new refusal.
- **Callers:** all six call sites (`farm.go:139`, `farmchoice.go:245` and `:303`, `farmroute.go:169`, `:362` and `:510`) now pass the config. No caller of the old string signature is left.
- **Red-checks I read in the fixer's context:**
  - Setting the `none` row's `farm_language` to `""` made `TestShipped_RowsKeepTheGateFactsOfEachLanguage/none` fail.
  - Disabling the second-document check made `TestParse_RefusesAMalformedTable/TwoYAMLDocuments` fail.
  - Both breaks were restored.

I made no further tool calls and created no throwaway repositories.
