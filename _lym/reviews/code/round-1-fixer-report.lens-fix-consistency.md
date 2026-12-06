```yaml
lens: fix-consistency
outcome: reported
```

No findings blocking; three stale twins found.

1. LOW — `internal/gatecli/doc.go` ~line 702, the python red-first paragraph. It lists the unjudged exits as no `{targets}` tier and "no tier's run ran a test". The changed code adds a third: no test is red and a changed test ran in no tier. The paragraph beside the changed `run` doc comment was left as it was.
2. LOW — `internal/gatecli/redfirst.go:111`, the Long help. It says "or whose tier runs ran none of the tests". That now misses the case where some tier ran tests but a changed test ran in none.
3. LOW — `docs/overview.md:1167`, the clause the fixer added for F10. It says "a Python run that ran none of the tests", with the same gap as item 2.

Checked and consistent:
- The `VenvDirName` and `ConftestName` renames: no leftover literal or old name in non-test Go code.
- `docs/languages.md:106` still holds.
- The F6 blast radius edit was not re-checked against its validator output, which passed.

Calls made:
1. `grep -rn` over Go and Markdown for `.venv`, `conftest.py`, "computed or --base" and "ran none of the tests", to find twins of the renamed constants and the doc claims.
2. `sed -n 680,715p internal/gatecli/doc.go`, because my context lacked that file's python red-first paragraph.

No throwaway repositories created.
