```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F5 change set against its surroundings and sets.

Sets left unchecked: none.

Findings:

1. **LOW**: F5's twin in `internal/farmserve/doc.go:125-136`, the package doc's trim description, was left unchanged.
   - Lines 127-131 list the one-item dependencies: Go module, NuGet package version, held dependency and Python. A crate directory is missing.
   - Lines 135-136 read "Bound: an extracted module or package counts as used when it was extracted. / Neither Go nor NuGet marks a later use."
   - `trim.go:31` and `:56-57` now name Rust crates and marking on use, but this doc names neither for the trim. Only line 180 says a crate directory's modification time is its last use.

2. **LOW**: two kind listings that F4's set reaches still omit cargo-lock.
   - `internal/farmwire/runmessages.go:52-53` (`LeaseRequest.Dependencies`) reads "the module versions of its go.sum, or the NuGet packages of its lock and assets files". After F1 this list also decides which crates a Rust run's directory source holds.
   - `internal/farmserve/doc.go:141-144` says what makes a Go module, NuGet package or Python package lacking, but not a crate (its `.cargo-checksum.json`).
   - Both already omitted uv-lock or npm-lock in part before this change, so the gap is partly older than the branch.

3. **LOW**: the `ALooseFileIsLeftOut` row of `TestCargoLockPrepareRun` (`internal/farmserve/rust_test.go`) no longer tests anything of its own.
   - `prepareRun` now walks only the named dependencies and never lists the cache, so `stray.txt` cannot be linked by any path.
   - With `named: {"serde"}`, the row asserts the same thing as `AWholeCrateIsLinked`.

Tool calls:
1. `grep` of kind names in farmlisten and farmwire comments: my context did not hold every listing site (F4's set).
2. `grep` of the Go module, NuGet and extracted wording in farmserve, plus `archives` references: needed for F5's and F2's sets.
3. `Read` of `farmserve/doc.go:118-187`: my context held only the grep lines and the later part of that file.
4. `grep` of `docs` for the used-when-extracted wording: needed to check for a docs twin of F5 (none found).
