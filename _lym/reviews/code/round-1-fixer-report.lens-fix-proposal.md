```yaml
lens: fix-proposal
outcome: reported
```

No findings that rise to the rubric's bar. The notes below are for judgment.

- **LOW, `internal/shuttleengine/doc.go:199`:** "so no bash it starts takes itself for the outermost shell and reads the user's ~/.bashrc". This is the same broad "no bash" claim F1 narrowed in `tenting.go:17`, and it was not narrowed. The reviewer judged it accurate, because "takes itself for the outermost shell" is a narrower condition. An interactive bash at `SHLVL=1` still reads the rc file, so it is not the same overclaim, but it is looser than the fixed text. The same applies to `docs/overview.md:840`: "so no bash inside takes itself for the outermost shell". I raise it only because the fix's twin was left as it was. It is not a wrong statement.
- **No issue with the proposed change.** The new wording ("non-interactive bash it starts on a socket") matches the review's table (`SHLVL=1` non-interactive on a socket: rc not read) and the `innerShellEnv` doc lines 13–15. The `tenting.go:17` rewrite into two sentences passed `lym loom lint-comments`. The gate ran before the final comment-only wording, which cannot change behavior.
- **No remaining overclaim in the other sites.** The test file comment at `agentpolicy_hub_linux_test.go:192` says "A bash so started", so it is scoped. The `docs/research` lines say "shell commands", which matches the non-interactive route.

Throwaway repositories created: none.

Tool calls made:
1. `grep -rniE "bashrc|SHLVL|shell level"` across the worktree (excluding `_lym`, `.lym`, `.scratch` and `.git`), to find sibling claims that repeat the "no bash" statement. My context did not hold them.
