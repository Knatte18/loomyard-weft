```yaml
lens: fix-consistency
outcome: reported
```

No findings.

I checked the change set for stale siblings and left twins.

- **Removed helpers:** no remaining reference to `registryPackage`, `extrasLock`, `lockWithOneWheel` or `sha256:00` in `internal/` or `docs/`. `worktreeWithLockText` is still used, by `worktreeWithLock` and the Archive test.
- **Other hand-written locks:** no `[[package]]` or `editable` lock text appears in any Go file outside `testdata/`. No twin of the removed hand-written locks was left behind.
- **`example.test` hits:** every hit is a URL or email in an unrelated package (board, pawl, loom, weaver, shed, shuttleparity). None involves uv.lock.

One thing I did not check: whether `docs/python-hub.md` or `docs/gate-farm.md` mention the dropped `py38` and `py313` rows by name. The grep covered `docs/` for the removed helper names, not for those rows.

Tool calls (1 of 6):
1. `grep` for the removed helper names, `sha256:00` and `example.test` in `internal/` and `docs/`, and for `[[package]]` lock text in Go files. My context holds the edited test files but not the rest of the repository.
