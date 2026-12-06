```yaml
lens: fix-consistency
outcome: reported
```

Findings (task: check the `doc.go` paragraph rewrite against its surroundings):

1. **LOW**, `internal/gatecli/doc.go:707`, the `RedFirstUnjudgedExit` bullet.
   - The bullet reads "a Python change's cannot be run or one ran in no tier". It does not state the cause the dropped lines gave: no tier of the key holds `{targets}` and sets `results: junit`.
   - It also drops the case where "no tier's run ran a test", such as every tier's markers deselecting the changed tests. "Cannot be run" plausibly covers both.
   - The closing clause ("or one ran in no tier") is ambiguous. It can be read as "some changed test ran in no tier", which is what the dropped line 706 said, or as "the change's tests as a whole ran in no tier".
   - Evidence: the dropped lines were "no tier of the key holds `{targets}` and sets `results: junit`", "no tier's run ran a test" and "no test is red and no tier's run ran one of the changed tests, a skipped test included". No caveat about a skipped test remains anywhere in the Python paragraph or the bullet.
   - The reviewer's candidate text carried the same trade-off, so this is minor.

2. **LOW**, `internal/gatecli/doc.go:690-698`, the Python paragraph.
   - The paragraph no longer says which files count as test-side: the language row's test files, `conftest.py` files, and files under a test directory of the row. It also no longer says that a parametrized case counts as red.
   - The reviewer's fix removed these lines, and it says each fact stays true. Both facts are now carried only by the doc comments in `redfirstpython.go`, which I did not read, so I could not confirm they state them.

No stale twins found:
- The `Bound:` line (698) and the exit-list bullet (707) agree with the paragraph.
- The line 703 wording "under the python scoper by node id" matches line 695.
- The C# paragraph at lines 684-688 and the Go bounds at lines 714-717 were untouched and do not depend on the dropped lines.
- I did not check `docs/overview.md` against the shortened text.

Tool calls:
1. Read `doc.go:684-717`, to see the changed paragraph and its surrounding exit-code list as they are on disk after the second edit, which my context lacked.
