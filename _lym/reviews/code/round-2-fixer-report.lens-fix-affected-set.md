```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix for F1 and F2.

**List (findings left unchecked):** none.

**Findings:** no findings.

- **F1:** I searched the lines the change adds to `reedengine`'s non-integration test files, from the review base to HEAD, for hand-written failures and fake scripting (`errors.New`, `fake.answer*`, `listErr`, "no server", "can't find"). There were no matches, so no other added row of that kind remains by those patterns.
- **F2:** the diff stat and log the fixer already ran show that only `attach_test.go`, `bindings_integration_test.go` and `windowsize_test.go` change between `8808bc6de` and `062712a75`, through `17021a0ea` and `062712a75`. The new sentence names all of them.

Tool calls:
1. `git diff <review base> HEAD` over `reedengine` non-integration tests, filtered for added fake answers and failures. My context did not hold the change's full added test lines.
