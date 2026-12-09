```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix of F2–F5 covers every member of each finding's set (twin lines, order/condition sites, blast-radius sites).

Findings: none.

- F5: the `orch-only workaround` placement sentence appears in `contracts/orchrole/role-findings.md:20` and `:34` (now consistent). The twin at `internal/orchcli/doc.go:95` ("They hold only what holds for that repository alone") carries no workaround clause, so no conflict with `role-findings.md:20`. `contracts/orchrole/orch-role.md:436` says "durable orch-only rules go in the orch rules", which agrees.
- F3: the render-order sentence appears in `internal/orchcli/rules.go:45` ("a new entry takes its render order", already general) and `:53` (fixed). Nothing else states the order rule (`internal/heddlecli/verbs.go` and `internal/heddlecli/doc.go` describe `--order` and list order only).
- F4: `legacyOrchRulesSlug` is used only in `internal/orchcli/rules.go` and `rules_test.go`. `rules_integration_test.go:52` asserts `orchRulesOrder` for a fresh entry, which the fix does not change. The condition carry has one site, and the test row covers it.
- F2: the `**Blast radius:**` value `agents` is a single line in `_lym/landing/summary.md`. `lym loom validate-description` returned `ok`.

Calls made:
1. grep for render-order and orch-rules placement phrases across `contracts` and `internal`, to find twin sentences of F3 and F5.
2. grep for the legacy slug, `orchRulesOrder` and the blast-radius line, to find every site of F2 and F4.
3. read `internal/orchcli/doc.go:86-99`, because the grep showed the twin line at `:95` without its context.

No throwaway repositories created.
