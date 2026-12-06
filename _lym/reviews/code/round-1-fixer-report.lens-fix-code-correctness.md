```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix-round changes (F1 comment in `seats.go`, F2 assertion removal in `spec_test.go`).

Findings: no findings.

- F1 changed only a doc comment on the `measureCallStandIn` constant. The constant's value is unchanged, so no caller is affected. `lym loom lint-comments` and `go vet` passed.
- F2 removed the `noTierDescription` constant and its use in the `wantInPrompt` list. `go vet ./internal/darnengine` passed, so no reference to the constant is left. The remaining row still asserts `noTierStep`. The fixer red-checked it: with the stencil's no-tier sentence broken, `TestDarnSpec/a_hub_with_no_test_tier_tells_the_gated_writer_no_test_run_exists,_and_names_no_measuring_call` failed with "lead prompt does not contain ... `noTierStep`". The fixer then restored the stencil, and `git diff --stat` showed only the two intended files. The gate was green on `./internal/darnengine` and `./internal/shuttleparity`.
- The row's `wantNotInPrompt` list is unchanged, so its negative checks hold as before.

Further tool calls: none. My context already held every changed file, the gate output and the red-check result.
