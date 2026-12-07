```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke.

**Critical behaviours and the tests that pin them**

1. **A fetched tarball is checked against the lock's SHA-512, and a mismatch leaves no file in the fetch root.** If this broke, unverified code would reach the farm. Pinned by `TestNPMLockArchive/ATarballOfAnotherDigestLeavesNoFile` (`internal/farmlisten/npmlock_test.go`), which checks the error and then walks the fetch root to confirm no file is left.
2. **A refused fetch (401/403) leaves no partial file and names the entry and the registry host.** Pinned by `TestNPMLockArchive/ARegistryThatForbidsTheFetchIsNamedWithTheEntry`. The 401 code is a single extra case, so no finding.
3. **`NPMContentFile` rejects a version or digest that would place a file outside the content directory.** If this broke, the farm cache could be corrupted. Pinned by the `TestHeldFiles` rows `NPMAVersionWithAParentStep`, `NPMADigestInUpperCase`, `NPMAShortDigest`, `NPMNoDigest` and `NPMNoName` (`internal/farmwire/dependency_test.go`).
4. **`receiveDependencies` accepts only content files from the stream.** It refuses index entries, other splits and files below a tarball; if this broke, the farm's shared cache could be corrupted. Pinned by the `TestIsDependencyFile` rows `NPMAnIndexEntry`, `NPMADigestSplitOtherwise`, `NPMAShortDigest` and `NPMAFileBelowATarball`.
5. **Each run's npm writes nothing into the shared content directory.** If it did, the shared state across runs would be corrupted. Pinned by `TestNPMLockInstallsOfflineFromTheRunsOwnCache` (`internal/farmserve/npmlock_integration_test.go`), which makes the cache read-only before the offline `npm ci`.
6. **The tarball selection: nested workspace dependency kept; link, workspace and foreign-platform entries skipped.** Pinned by `TestNPMLockTarballs`, rows for x64 and arm64, with an exact count.
7. **The local causes: git source, no SHA-512, lock version 1, no lock.** Pinned by the four `TestNPMLockTarballs` error rows.
8. **A held tarball is found by its digest, and a tarball of another digest counts as missing.** Pinned by the `TestMissingDependencies` rows `AnNPMTarballWithItsContentFileIsHeld` and `AnNPMTarballOfAnotherDigestIsMissing`.
9. **`markUsed` advances the held tarball's time and leaves the missing one's alone, so trim evicts in LRU order.** Pinned by `TestMarkHeldDependenciesUsed/AnNPMTarball`.
10. **Each tarball is one trim item.** Pinned by `TestCacheItemsOfEachLanguage/TypeScriptKeepsEachTarballAsOneItem` (`internal/farmserve/trim_test.go`).
11. **The uv-lock refactor still checks a wheel's SHA-256.** Pinned by the existing `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks` (`internal/farmlisten/uvlock_test.go:118`, assertion at :143).

**Behaviours with no pinning test, judged not critical**

- **`runRequest` calling `prepareRun` before the first command.** No farmserve test asserts that a run's environment carries `npm_config_cache`; the grep over `internal/farmserve/*_test.go` matched no `prepareRun` or `npm_config_cache` outside the npm integration test. If the call broke, every TypeScript farm run would fail loudly on an offline cache miss. That lands no wrong code and corrupts no state, so it is not a finding.
- **`hubNodeArch`'s Go-to-Node mapping and the negated (`!`) platform lists.** A break here fails the farm install loudly or sends extra tarballs. Each is a single case, so not a finding.

**Narrow tests**

`TestNPMLockTarballs` (the lock read) and `TestNPMLockArchive` (the fetch) test different surfaces and are both table-driven. The farmwire, `TestMissingDependencies`, `TestMarkHeldDependenciesUsed` and trim additions are rows in existing broad tests. None is narrow enough to merge.

**Findings:** none.

Tool calls:
1. One grep over the farmlisten and farmserve test files. It looked for the existing uv-lock archive and SHA-256 test, the runner tests, and any assertion of `prepareRun` or `npm_config_cache` in farmserve tests. My context had the diff's tests but not the pre-existing ones.

I created no throwaway repositories.
