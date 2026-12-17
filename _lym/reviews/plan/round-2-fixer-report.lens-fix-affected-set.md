```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F8 fix, rerunning F8's search for references to `gocmdenv.Local`, plus `pinned`, which the fix also deletes.

Findings left unchecked: none (F8 is the only finding).

no findings

The repo-wide search (excluding `_lym`, `.lym`, `.scratch`, `.git`) shows every member covered:
- **Production callers:** `internal/farmlisten/language.go:128` and `dependencies.go:414`, both moved by card 16.
- **Test callers:** the two rows of `internal/gocmdenv/gocmdenv_test.go`, which the card's Intent drops or converts.
- **Callers of `gocmdenv`'s `pinned`:** `Local` and `LocalReadOnly` only. The `pinned` hits in `reedengine` and `slackengine` are other symbols.
- **Comments naming `Local`:** `gocmdenv.go` on `Local` and `LocalReadOnly`, and `doc.go`, all covered by card 16's Delete and Edit targets.

Tool calls (1 of 6): a repo-wide grep for `Local` and `pinned` references, since my context held only searches narrowed to some directories and file types.
