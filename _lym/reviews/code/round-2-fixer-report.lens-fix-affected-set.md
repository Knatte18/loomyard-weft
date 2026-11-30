```yaml
lens: fix-affected-set
outcome: reported
```

Checking the F8 fix through the fix-affected-set lens: does it cover every declaration or use of the pane cap key name?

Findings left unchecked: none.

no findings

A search of all tracked files shows the literal `pane_memory_max_mib` is no longer declared a second time in Go production code. What remains:
- The new constant (`internal/reedengine/config.go:16`).
- The yaml struct tag, which has to stay a literal.
- Comments in reedengine.
- A test message.
- The two yaml templates.

`reedModule` and `paneMemoryMaxKey` have no remaining references.

Tool calls:
1. `git grep` for the key and the removed identifiers with a `:!_lym` exclusion. It failed on the pathspec syntax. The parent's search covered only `internal`, `cmd` and `docs`, and only `.go` and `.md` files.
2. The same `git grep` over all tracked files, without the exclusion, for the same reason.
