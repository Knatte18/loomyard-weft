```yaml
lens: code-tests
outcome: reported
```

**Per critical behaviour — the test that pins it**

- **Trim follows no shared-cache link** (`internal/farmserve/trim.go:126-157` walking from the link paths via `fileItems`/`moduleCacheItems`/`dotnetLanguage.cacheItems`): no test pins it. Not critical: the behaviour exists only in the non-root test mode; a break would let one test server remove another's cache files mid-run, failing a test, landing no wrong production code and losing no record. No finding.
- **`linkSharedCaches` replaces each cache dir with a link** (`internal/farmserve/ramroot.go:107-121`): no test pins it (grep finds no `SharedCaches`/`linkSharedCaches` in any farmserve or lymfarm test). Not critical: a break degrades to a warned, unshared cache in the root — slower test runs, still correct. No finding.
- **`-test-caches` parsed only beside `-test-root`** (`cmd/lymfarm/main.go:261-267`): no test pins it; single flag, not critical. No finding.
- **`lymtemp` `run.remove` opens read-only directories before removal** (`internal/lymtemp/run.go:82-85`): `removeTreeMakingWritable` itself is pinned by the read-only and unreadable rows in `internal/lymtemp/sweep_test.go:103-109,179`; no test drives `Remove` over a read-only tree. Not critical: a break returns an error from `Remove` and leaves the run directory until the next process's sweep removes it with the same helper (`internal/lymtemp/sweep.go:70`, `root.go:58`); no data loss or record corruption. No finding.
- **The .NET "packages it lacks" test keeps its own caches** (`internal/gatecli/farmdotnet_integration_linux_test.go:246-247`): test setup, pinned by that test's own `SentDependencies` and `cachedPackages` assertions (`:300-302`, `:309-312`). Covered.

**Narrow tests the diff adds:** none — the diff adds no test function, only rig flags and one rig field.

**Findings:** none.

Tool calls:
1. Grep of `internal/lymtemp` tests for `Remove`/chmod rows and of farmserve/lymfarm tests for `SharedCaches`/`linkSharedCaches` — the manifest held `sweep_test.go:179` by name but not which rows cover read-only trees, nor whether any test covered the new option.

No throwaway repository created.
