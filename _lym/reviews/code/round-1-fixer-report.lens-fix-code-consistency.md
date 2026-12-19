```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1–F4 change set agrees with its surroundings.

**Finding sets left unchecked:** none.
- **F1:** the other descriptions of the Codex cache root (`codexengine/doc.go:23`, the `readyHome` doc comment, `docs/overview.md:1019`) still hold with the unresolvable case left out.
- **F2:** no other statement in the shipped policy or the live docs says a tented Go start downloads a toolchain. `docs/research/tent-grants-by-tool-query.md:475` is research about tools in general, and the fix does not reach it.
- **F3:** the trailer commit names all five tests that call `confineTaskStart`.
- **F4:** `internal/shuttleengine/doc.go:73` is the only site, and the lines around it still read correctly.

no findings

Note for the fixer, not a finding: `TestAgentPolicy_MatchesTenterLymAgentTestData` requires tier 1 (`internal/tenting/agentpolicy_test.go:40`). The F2 gate's output summary shows `./internal/tenting` targets run only in tier0, and tier1 only as 5 guard tests, so it does not show that this test ran. The test ignores comments, so the risk is low. `lym gate test --tier 1 ./internal/tenting` would confirm it.

Tool calls:
- grep for `GOTOOLCHAIN=auto` and toolchain downloads in `internal`, `docs` and `pattern`: my context held only `.go` and `.yaml` hits under `internal`.
- grep for "agent cache" in the codexengine, shuttleengine and docs descriptions: my context did not show the prose twins.
- grep for the policy copy test and the `grants.yaml` header: my context showed neither the test's comparison nor the header.

No throwaway repository was created.
