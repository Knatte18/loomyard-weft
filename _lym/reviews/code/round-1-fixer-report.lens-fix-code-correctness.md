```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** correctness check of the code the fixer changed for the round-1 review findings.

no findings

I traced each added or changed branch against a concrete input: the notice write and removal, the teardown and early-exit causes, the way forward, the driver rule and envelope decode, and the report failure tally. I found no wrong result and no broken caller. F5 and F6 have no new test, which the test-economy rule allows.

Tool calls:
- One grep of `_test.go` files under `internal` and `cmd` for tests expecting the teardown stop's old `loop-exited` cause: my context only had such a search for `loop-ended-by-lym` and for tests in `internal/shedverbs`. None outside `internal/shedverbs` asserts the teardown's cause.
