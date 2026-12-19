```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log. I looked for content to move or cut, applying the completeness-before-leanness test.

1. **MEDIUM — Open risks, second bullet (`test-cut-webster`/`test-cut-shed`).** A requirement sits inside a risk, and the bullet is no real risk.
   - Evidence: the bullet says "no conflict is expected", so it raises no question for the parent. Yet it carries a rule the plan writer needs: "a deleted export-for-test that another package's test uses stays".
   - The plan writer reads risks as context, not as rules. Move that rule into D5's Deleted/Kept lists, for example under Kept: "an export another package's tests use". Then drop the bullet.
   - It also pulls against Scope Out's "beyond what a deleted export forces". If such exports always stay, no kit change is ever forced. Pick one wording.

2. **MEDIUM — D7 restates `PATTERN-test-speed`.**
   - Evidence: D7 decides nothing new. It restates repo rules that bind regardless: `tiergate.Require`, one tier per file, no spawn at tier0, `t.Parallel`.
   - Its acceptance bullet ("the tier lint and `cmd/lym/tierpurity_test.go` pass") is already implied by D1's "every gate passes".
   - Fold D7 into one Constraints line naming `PATTERN-test-speed`, and drop the D7 decision and its criterion. One decision should stay: "a D2 row never calls the exec its function was split from". Move it into D2's bound, where it belongs.

3. **LOW — D1, the commit-history sentence.** The five-commit list (`7a25dac71` … `1775c4d8e`) is history the plan writer doesn't act on. Keep only the conclusion: loomcli's rules already moved, so its work is the tier0 fold of D5 and the tier1 fold of D4. The list belongs in the support log's Turn 2, which already summarises it.

4. **LOW — Auto-mode assumptions.**
   - Evidence: "D1, D2, D3 and D4 were auto-picks; the question ledger gives each" points the plan writer at a file it never reads.
   - The second bullet (loomcore in scope) repeats the Scope In bullet. One home is enough: keep Scope, and reduce this section to the assumption itself without repeating it.

5. **LOW — Constraints, the `PATTERN-sole-parsers` line.** Evidence: its second half, "no test of another package parses a plan by hand", governs packages this task's Scope puts Out. Only the kept `TestValidate_GoldenFixture_ZeroFindings`, already in D5, bears on this cut. Cut the line, or trim it to that name.

6. **LOW — The first open risk repeats D6.** Evidence: D6 already says the description names a parent landing merged in between, and gives `git-reads-in-process` as the reason. The risk adds only the stage name, so trim it to one line or drop it.

7. **LOW — D4's rationale and bound.** Evidence: "no flow raises a package's cost baseline" repeats the D4 acceptance criteria on loomcli and planglyph git calls, and the `PATTERN-test-speed` constraint. It is harmless, but it is a third statement of the same rule.

No relocation is needed in the support log. Its Rejected alternatives and ledger hold deliberation only.

Tool calls: none.
