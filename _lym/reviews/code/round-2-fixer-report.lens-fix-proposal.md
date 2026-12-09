```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F6 proposal, which replaced line 3 of `_lym/landing/summary.md` with the new text.

Findings: none.

Checks against the context:
- **Pointer to Design decisions.** The new line says the repository and operator heddle entries are applied after landing, "as Design decisions lists". The Design decisions section (lines 31–37) lists exactly those writes: `repo-orch-rules` for the repository, `operator-rules` for the operator layer, and the removals. The pointer holds.
- **"Every rule the shipped text holds".** This is accurate. The shipped text covers the orch role, the board policy and the stencils, and every rule that moved there stands once. The rules left in the store entries are the ones that wait for the post-landing writes.
- **Validator.** `lym loom validate-description` returned `ok: true`. The line is long, but the validator accepts it, and it carries no `**Door:**` or `**Blast radius:**` prose.
- **Names of the tooling.** The summary sits under `_lym`, which is outside that rule.
- **Wider scope.** The change touches only line 3, as the review's `fix` asked.

Tool calls: none. My context already held the review, the changed file and the validator output.
