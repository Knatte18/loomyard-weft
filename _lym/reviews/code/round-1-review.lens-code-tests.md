```yaml
lens: code-tests
outcome: reported
```

code-tests lens: for each behaviour the diff adds or changes, the test that pins it, or none.

**Behaviour → pinning test**

1. `Set` replaces an existing base-layer file through a rename, instead of rewriting it in place (`set.go:113`). Pinned by the `TestSet` row "other keys keep their values" (`set_test.go:227`), using the `SameFile` check at `set_test.go:509`.
2. `Unset` replaces the file through a rename (`set.go:146`). Pinned by the `TestSet` row "an unset removes every old key it is told" (`set_test.go:114`) and the same check.
3. `setSparse` replaces an existing file through a rename (`set.go:239`). Pinned by the `TestSet` rows "sparse worktree file keeps its own keys beside the key set" (`set_test.go:312`) and "hub default layer write into a present sparse file…" (`set_test.go:200`).
4. `setEntries` replaces an existing file through a rename (`set.go:171`). **None.** The only `jsonEntries` row (`set_test.go:395`) is a refused write with no existing file, so `SameFile` never runs for this path.
5. `scaffoldIfMissing` writes through `AtomicWriteBytes` (`edit.go:91`). None. Creating an absent file has no in-place window that a test could tell apart. The one observable change is the file mode, now 0600 instead of 0644, and no test asserts a config file's mode. A grep for `Mode()` and `Perm()` in the configengine tests found nothing.
6. `Edit` restores a refused override through a rename (`edit.go:213`). **None.** `TestEdit` checks no inode; a grep for `SameFile` finds only `set_test.go:509`.
7. `EditPath` restores the entry bytes through a rename after an empty save (`edit.go:273`). **None**, for the same reason.
8. `rereadListenerConfig` reads a readable file, including a real change to farm off. Pinned by `TestRereadListenerConfig/AReadableFileIsRead` (`farm_test.go` diff line 88).
9. `rereadListenerConfig` keeps the last config for an empty hub file. Pinned by `AnEmptyFileKeepsTheLast`.
10. It keeps the last config for a whitespace-only hub file. Pinned by `AWhitespaceFileKeepsTheLast`.
11. It keeps the last config for an unparseable file. Pinned by `AnUnparseableFileKeepsTheLast`.
12. It keeps the last config for an empty **machine** file: the loop at `farm.go:179` walks every file `ConfigFiles` returns. **None.** Every row writes only the hub file, so a loop that checked only `files[0]` would pass.
13. A comment-only gate file still loads normally (claimed in `summary.md`). None. No row would fail if the `TrimSpace` check became a parse-to-empty check.
14. `runFarmListen`'s `draining` closure calls `rereadListenerConfig` (`farm.go:136`). No tier0 row covers this wiring. It is a one-line delegation of the earlier inline logic, so I found no gap worth raising.

**Findings**

- **LOW, design**, `internal/configengine/set_test.go:395`: no `TestSet` row writes a JSON-entries spec over an existing file. If `setEntries` went back to `os.WriteFile`, no test would fail. Evidence: `set.go:171`, `set_test.go:395-404`, `set_test.go:509`.
- **LOW, design**, `internal/configengine/edit.go:213` and `edit.go:273`: the two edit-restore paths now write through a rename, and no test pins that. `TestEdit` asserts no inode change, so a revert to `os.WriteFile` passes. Evidence: the grep for `SameFile` matches only `set_test.go:509`.
- **LOW, design**, `internal/gatecli/farm_test.go` (`TestRereadListenerConfig`): no row covers an empty machine-layer file, though the guard loops over every file `gateslot.ConfigFiles` returns. A guard limited to the hub file would pass every row. Evidence: `farm.go:179`; the rows in the diff of `farm_test.go` write only `hubFile`.

Tool calls:
1. Grepped `TestSet` row fields and the Edit test functions, to map each write path to its rows. My context held only the runner at `set_test.go:420-514`.
2. Grepped the `SameFile` and `Mode` assertions and the machine-file references in the tests, to check whether `TestEdit` or the farm tests pin an inode, mode or machine file. Those files were not in my context.
