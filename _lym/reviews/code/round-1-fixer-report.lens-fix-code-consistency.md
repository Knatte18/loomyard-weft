```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 fix agrees with the code around it, and that it covers every line in the set its finding is about.

Unchecked sets: none.

No findings.

- The finding is about one set: the flag lines in the `set` command's Long help. Every `^  --` line in `internal/heddlecli/*.go` now starts its description in the same column. That covers verbs.go:227–230, :233 and :236, and the continuation lines under :230 and :233 line up with them too.
- No test or other help text quotes the changed line. The `--layer lym` mentions in `remove`'s Long text (verbs.go:329, :334), `cli.go:69`, `doc.go:22`, `template.yaml:1` and `codexengine/developerinstructions.go:51` are prose rather than flag-column lines, so none of them needed the same change.

I created no throwaway repositories.

Tool calls:
1. `grep -- "--layer lym"` over `internal/` and `docs/`: my context had no other sites naming the flag, so I searched for any that should have had the same change.
2. `grep "^  --"` over `internal/heddlecli/*.go`, measuring where each description starts: my context showed only verbs.go:215–249, so I checked every other flag line in the package for the same misalignment.
