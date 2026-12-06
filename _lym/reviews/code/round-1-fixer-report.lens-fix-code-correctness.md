```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 and F2 fix through the fix-code-correctness lens.

Changed code: `startFarmProcess` in `internal/testkit/lymbin/farm_linux.go`, plus the package doc in `lymbin.go`.

Walkthrough:
- `StartFarm` passes `Cloneflags = CLONE_NEWUSER|CLONE_NEWNS`. `Cloneflags&CLONE_NEWUSER` is non-zero, so a start failure calls `tb.Fatalf` with the original text, unchanged.
- `StartUnprivilegedFarm` passes `{Setsid: true}`. `Cloneflags` is 0, so the mask is 0 and a failure calls `tb.Fatalf("lymbin: start %v: %v", argv, err)`. For a missing `bash` the message no longer names a namespace.
- `Cloneflags` is a `uintptr` and `CLONE_NEWUSER` is an untyped constant, so the expression compiles. `go vet` and the comment lint passed.
- `tb.Fatalf` ends the test with `runtime.Goexit`, so the second `Fatalf` is unreachable when the first fires. There is no double-report path.
- Callers keep their signatures, so none are broken. `startFarmProcess` is unexported, and its only callers are the two farm starters.
- No test was added or changed, so the red-check does not apply. A test that asserted the old failure text would have been the only other risk, and the diff shows none.
- F2 changes only comment text. Its wording matches the `PATTERN-test-isolation.md` bound, and the line breaks follow the semantic-line rule.

no findings

No further tool calls were made, and no throwaway repositories were created.
