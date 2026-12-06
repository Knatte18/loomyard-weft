```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F1 (recordings and their expectations):** All five recordings under `testdata/junit` were rewritten in one record run, and none holds the hand-written path. The search for `rec2`, `/home/user` and `python3.14` finds no other reader of the `collection-error.xml` or `passed.xml` text. Every `/home/user` hit is unrelated test data in other packages. The reader test is the only place that quoted the path and the interpreter frame, and the fixer updated it.
- **F4 (unchecked `records[len(records)-1]`):** The same unchecked index appears at `farmdotnet_integration_linux_test.go:212`, `farmroute_integration_linux_test.go:432`, `farmrun_integration_linux_test.go:785` and `farmrun_integration_linux_test.go:875`. The review named only `farmpython_integration_linux_test.go`, and none of these files is in this review's range, so I raise nothing. Even if the sibling at `farmdotnet_integration_linux_test.go:212` has the same flaw, it falls under the rubric's rule against proposing improvements the review never asked for.
- **F3 (`requireManagedPython`):** It has one call site, so no set premise. I did not check it.
- **F2:** It is a `decision`-class finding that went to the parent, so I did not check it.

Calls made:
1. Grep for `rec2`, `/home/user`, `python3.14` and `importlib/__init__` across `internal`, `docs` and `_lym/landing`, to find other users of the replaced path and frame. My context held no such search.
2. Grep for `len(records)-1` and `records[0]` in the gatecli tests, to find the other sites with F4's pattern. My context held no such search.

No throwaway repositories created.
