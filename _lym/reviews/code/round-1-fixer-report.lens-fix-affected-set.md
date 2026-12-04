```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set self-check of the fixes for F1–F5.

Findings left unchecked: none.

no findings

- **F1:** The search outside test files found no remaining text saying that no agent session starts the run, or that only the operator's own shell makes it. The other "own shell" and "no agent session" hits are about unrelated subjects. The `cli_test.go` doc comment and `wantRefusal` literal were updated, as shown in my context.
- **F3:** The operator-ask under this limit appears in `orch-role.md` and in the `decision add` help. Both now name the narrower run under full autonomy.
- **F4:** The arbiter stencil now states the limit. The other record sites in `contracts` are the parent's, covered by the orch role and the verb help, or the sampler's, which records operator decisions.
- **F2 and F5:** Each concerns a single site, and both are changed. The change description matches the new texts.

Tool calls:
- `git grep` for the overclaiming phrases and whole-tmux-run wording, plus `cat` of `_lym/landing/summary.md`: my context held only the earlier narrower grep and the summary as a series of edits.
- `git grep` for `--by arbiter|parent|operator` recording sites in `contracts`: my context had not listed the other sites that record decisions.

No throwaway repositories created.
