```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking that the sentences added to card 8 hold against the code at HEAD.

no findings

The added claims held where I checked them:
- `internal/gitshim/read.go:397` compares `repo.Toplevel` with `LYM_WORKTREE`. Line 404 also uses it to rewrite pathspecs, which the allowlist reason leaves out without saying anything false.
- `tmuxkit.Main` returns 2 on a positional first argument (`internal/testkit/tmuxkit/tmuxkit.go:135`).
- The sandbox reason's "exercised by" holds for `internal/creelcli` through card 11's tier2 end-to-end test, which lands after card 8.

Tool calls:
- grep of `read.go`, cards 06/09/11 and `tmuxkit.go`: my context lacked how `Toplevel` is used, those cards' tests and where `Main` calls the reexec guard.
- sed of the test sections of cards 06 and 11: my context lacked what the `creelcli` tests exercise.
