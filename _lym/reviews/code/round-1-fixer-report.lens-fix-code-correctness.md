```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1, F2, F4 and F5 change set.

**LOW** — `internal/langtable/preset.go`, `parsePresetSetting`'s new quoted-scalar refusal, and the new sentence in `docs/languages.md` ("A scalar value is spelled unquoted ... the table refuses a quoted one")

Some string values cannot be spelled unquoted, so the refusal's "want it unquoted" cannot be carried out for them.

- **Concrete inputs:** `a: ""` for an empty string is refused, and a plain empty value is `!!null`, which is also refused. `a: "{ [ -f x ] } || y"` or `a: "k: v"` is refused too, and written unquoted it parses as a mapping or fails to parse.
- **Only remaining spelling:** a block scalar (`|-`), which neither the message nor the doc names.
- **Shipped presets:** none holds such a top-level scalar, so nothing breaks today.

Otherwise no findings:

- **F2 branch:** `CommitWritten` (lock, write, judge, stage and commit) produces no `*PushFailedError`, so the match means the commit landed. A write failure and a non-push commit error still reach `failure()` and stop. The board refresh covers the unpushed module.
- **F2 test row:** it failed with the branch disabled.
- **F5 test row:** it failed with the style check disabled.
- **Restores:** both breaks were edited back to the committed text. The fixer's following `git status` and `git diff` call printed nothing from git ahead of the rubric text, so the tree is clean.

Further tool calls: none.
