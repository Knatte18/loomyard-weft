```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the set searches behind F11 and F1 against the fixer's edits to cards 10 and 11.

Findings left unchecked: none.

no findings

- F11: the only process-global state in card 10's source files is `t.Setenv("HOME")` in `serverconfig_integration_test.go` and the version probe in `slacktoggle_test.go`, plus the socket-directory check. All three tests now go to the serial companion.
- F1: step 4's scope takes every non-`_integration_test.go` file. No `_integration_test.go` file holds a `Require(t, 0)` test, so no tier0 test falls outside it.
- F1, platform-bound tests: the constrained files' imports show no unix-only symbol except `unix.Auxv`, which step 4 handles by deletion. `tmuxProcessName`'s test is a pure table that stays put. The `reedengine_test` helpers collide with no name in the package.

Tool calls (all under `internal/reedengine`):
1. Grep for global-state setters in `*_test.go`: the context showed only some of the files.
2. Grep for build constraints, `unix.`/`syscall.` uses and tier0 gates in integration files: the context did not list them.
3. Grep for name collisions and read `tmuxProcessName`: the context did not show the helper names against production or that function body.
