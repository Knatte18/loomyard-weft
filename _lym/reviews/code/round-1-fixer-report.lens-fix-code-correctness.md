```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (fix-code-correctness lens).

no findings

- **The only code change:** this is the ended-review check in `TestListHubs` (`internal/viewcli/hubs_test.go`). `inbox` is already declared earlier in the function, so the plain assignment compiles.
- **Ended review:** with `ReviewEnded: true` and the filter in place, the inbox holds `<b>T1</b>` (the halted run) and no "pull request #7", and the test passed.
- **Filter removed:** with `|| !facts.AwaitsWord` dropped, the #7 item renders and the test failed at `hubs_test.go:158`.
- **Empty inbox:** the new `haltedName` condition fails it, since `<b>T1</b>` would be absent.
- **Production code:** `runs.go` was restored. `git diff --stat` before the F2 commit listed only `hubs_test.go`.
- **Other changes:** the F1 and F3 edits are documentation only, so no signature or caller changed.

No further tool calls, and no throwaway repositories.
