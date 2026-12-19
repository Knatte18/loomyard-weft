```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

no findings

- **`fetch.all` on:** `fetchesInOneRun` answers false, so `Fetch` runs the plain fetch and then the prune of origin. A value `ParseConfigBool` rejects also takes that path, and `fetchesInOneRun` has no caller besides `Fetch`.
- **New assertion:** it fails with `fetch.all` dropped, as the parent's red run showed. `TestFetch_RemoteAdvanced` now takes the two-fetch path. The one-run path's advance of `origin/main` is still asserted at `internal/gitrepo/remoterefslock_integration_test.go:467-470`.
- **`initQuietBare`:** `autoGCOffSettings` holds the same pairs as the literal it replaced.

Tool calls:
- I grepped `internal/gitrepo/*_test.go` for `Fetch()` callers and read the surrounding lines of `remoterefslock_integration_test.go`. My context did not show whether another test still asserts that the one-run path advances a tracking ref.

I created no throwaway repositories.
