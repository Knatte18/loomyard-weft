```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed changes (F1–F6) as the fixer carried them out.

**LOW: F2, the start guard at the top of `runFarmListen` (`internal/gatecli/farm.go`)**
- **Summary:** the direct-`listen` integration tests now depend on the session not being narrowed.
- **Case:** with `LYM_AREA_NARROWED=1` inherited by a local tier run, `RefuseHubDaemonFromSession` refuses before anything else. `internal/gatecli/farm_integration_linux_test.go:264` then gets no listener. The `requireRefusal(..., "listen", ...)` rows at lines 236-257 get the narrowed-session refusal instead of the text they want.
- **Evidence:** `setTempEnv` in `internal/testkit/tmuxkit/tmuxkit.go` unsets `LYM_TENTED` but not `LYM_AREA_NARROWED`. No gatecli or testkit file sets or clears it.
- **Limits:** I did not run this case; it follows from the code. The tier run passed because it ran on the farm. `lym gate farm pair` already carries the same guard (`pair.go:162`), so tests that drive `pair` through the real binary should already hit this.

I found no breaking case for F1, F3, F4, F5 or F6.

Tool calls:
- One grep for `SessionNarrowedEnv`/`LYM_AREA_NARROWED` and for the wording of the placement refusal. My context lacked who else sets or clears the variable, and what a `Refusal` prints.
