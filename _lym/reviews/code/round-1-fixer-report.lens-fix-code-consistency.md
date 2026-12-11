```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1, F2, F4 and F5 changes.

Findings whose set I left unchecked: none (F3 is a decision finding and was not changed).

no findings

Tool calls:
1. Grep for tenter policy mentions in `internal`, `cmd` and `docs`, to find F4 and F5 twins that my context's narrower searches could miss.
2. Grep for prime-dobby duty lists and references to the moved test (F5, F1), which my context did not hold repo-wide.
3. Grep of `internal/beamcli/cli.go`, `README.md` and `_lym/landing/summary.md` for twin claims; none of these were in my context.
4. Grep of the watch's tests and `loop.go` for the old change-line claims, since my first search left out test files.

No throwaway repository created.
