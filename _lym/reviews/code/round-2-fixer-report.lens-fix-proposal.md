```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals for F1 and F2.

**F1**

- **LOW:** `internal/shuttleengine/config.go`, the new `DirNames: []string{lymdirs.LymDirName, lymdirs.DotLymDirName}` in `withStrayLymDirs`. The proposal moves the names to the caller, and no test pins that the caller supplies them.
  - **Evidence:** a grep of `internal/**/_test.go` for `lym-dir-outside-anchor`, `withStrayLymDirs` and `StrayLymDirs.DirNames` finds hits only in `internal/shellguard`, which builds its own `sampleStray`.
  - **What breaks:** if `DirNames` is dropped at the call site, `strayLymDirsPattern` gets no spellings and `dir` becomes `()`. `target` then matches at any path-breaker or end of text, so `tee x`, `mkdir x` and `> f` would be refused in every subdirectory-anchor session, and no test I found would fail.
  - **Before this fix:** the names were a package variable, so they could not be left out.
  - **Limit:** the shipped code is correct. This is only an unpinned wiring point.

The rest of F1 holds. The one production constructor fills `DirNames`, and the parent's gate run compiled the dependents and passed.

**F2:** no findings. `fabricengine.Fabric.PathsAt`, the `internal/loomcli` wiring and the envkit stub all exist, and the halt sentence matches `strayLymStop`.

Tool calls (1 of 6):
- Grep over the `internal` test files for the row name and the wiring symbols: the context showed only a grep for `StrayLym`, with its output partly truncated.

No throwaway repositories created.
