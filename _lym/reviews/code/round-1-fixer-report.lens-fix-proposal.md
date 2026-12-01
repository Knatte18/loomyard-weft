```yaml
lens: fix-proposal
outcome: reported
```

no findings

- The repo-wide search found the new names only in the six `internal/fabricengine` files the fixer edited. No old-name use remains in code or docs.
- The two `docs/research/.../calls.tsv` files matched the search. They are recorded measurement logs, so old names there do not go stale.
- Nothing outside the package imports these test-only names. They live in `export_test.go`, so no other package's tests can break.
- The new names fit what the helper does. It adds a recorder to the registry for a root and drops it on cleanup. It no longer swaps the seam, which `init` sets once.

Tool calls:
1. `grep -rnIE` for old and new names over the whole repo, excluding `.git`, `_lym` and `.lym`. The context held only the earlier `internal/` `.go` search, and a rename can also leave stale names in non-Go files or other directories.
