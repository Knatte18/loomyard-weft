```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches behind F1 and F2 and check the fix covers every member.

Unchecked findings: none.

No findings.

- **F1 (pseudo-terminal openers):** in `internal`, `cmd` and `tools`, only `internal/testkit/ptykit/ptykit_linux.go` still opens a pseudo-terminal. The other matches are path strings, area-ruleset grants or unrelated `openTerminal` window seams. The standalone research programs under `docs/research` are not test support. No reference to the deleted `terminal_*_test.go` files turned up in `internal`, `docs` or `pattern`.
- **F2 (skips by design):** the change set adds no `t.Skip` against the merge base. The darwin `t.Skip` in `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` is not part of this change, so it is out of scope.

No throwaway repositories created.

Tool calls:
1. `grep` for pseudo-terminal opening idioms across `internal`, `cmd` and `tools`: my context held only a narrower `ptmx`/`TIOCSPTLCK` search from before the fix.
2. `git diff` against the merge base for `t.Skip`, plus `grep` for the deleted file names and `openTerminal`: my context lacked the post-fix state of both.
