```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F5 fix change set.

Unchecked sets: none. I searched the callers for F2 and the doc and comment twins for F1 to F4. F5 is a single site.

- **LOW**, `internal/raddleparser/doc.go:22` (twin of the changed comments in `check.go`):
  - **Summary:** the package doc still says a foreign `depends_on` "is judged by a function in the BoardContext against that hub's board".
  - **Evidence:** the fix removed "against that hub's board" from the `dependencies()` doc and "that hub's board holds the entry" from the `BoardContext.ForeignDependency` doc. For a filing, `raddlecontext.go` now passes `requireEntry=false`, so no board is read.

The one caller of `CheckForeignDependency` passes the new argument. The two changed spec lines in `raddle-proposal-spec.md` match the code.

Tool calls (3):
- `git grep CheckForeignDependency` with an exclude pathspec failed with a pathspec error and read nothing.
- `git grep` for foreign-wait and `board_checked` wording in contracts, docs and the raddle packages: my context had only partial greps of those docs.
- `git grep CheckForeignDependency` over `internal`, `cmd`, `tools`, `contracts` and `docs`: needed to confirm the callers after the signature change.
