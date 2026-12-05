```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

The F1 fix covers every site in the set I searched. A repo-wide grep for `every other line`, `any other status line` and `pane only` found the old phrasing only at `contracts/orchrole/role-autonomy.md:312`, where it is now replaced. The other hits are unrelated Go code and pattern text. The sibling sites that restate the rule already agree with the narrowed wording:
- `role-triage.md:33-34` and `role-autonomy.md:244-247` say a released line is pane-only.
- `role-slack.md:21-22` says a reply meant for the operator opens with `[operator]`, and treats a status line such as a released line as not meant for the operator.

Findings left unchecked: none. F1 is the only finding.

Tool calls (2):
1. A grep for the old pane-only phrasing across `.md`, `.go` and `.yaml` files, to find twin sites the fix might have missed. My context did not hold the rest of the repo.
2. A grep of `contracts/orchrole/*.md` for `released` and `[operator]` lines, to confirm the sibling statements of the Slack rule agree. My context held only the `role-autonomy.md` span.

Throwaway repositories created: none.
