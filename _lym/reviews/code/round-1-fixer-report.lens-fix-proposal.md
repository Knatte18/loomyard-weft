```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out.

**BLOCKING: `ssh -F "$HOME/.ssh/config"` in `gitNetwork` (`internal/areacli/survey_linux_test.go`)**
- **Problem:** inside the area this ssh exits before it connects, so a new walk no longer exercises ssh at all. F1 was fixed with `-F` added to the reviewer's options.
- **Why:** the area does not grant `~/.ssh/config`. The report's design question 5 says "`~/.ssh/config` is not granted". ssh treats an `-F` file it cannot open as fatal.
- **Evidence:** `ssh -G -F /nonexistent/config git@github.com` prints `Can't open user config file …` and exits 255. A permission denial takes the same open-failure path.
- **Effect:** the shakedown is unaffected, but a walk would record a denial on `$HOME/.ssh/config` and nothing about known_hosts or the agent.
- **Report:** the added sentence "so a new walk does not reproduce the `$REALHOME/.ssh` rows" leaves out this new failure.
- **Suggested change:** use `-F none`. It reads no user or system config, so the real user's config still stays out. A new walk then also no longer reads `/etc/ssh/ssh_config`, which the report's `/etc` row lists, so the added sentence should cover that. The comment "names only files of the rig's home" still holds.

I found nothing wrong with the F3, F4 or F5 proposals.

Tool calls:
- `ssh -G -F /nonexistent/config`: my context did not show how ssh behaves when the `-F` file cannot be opened.

No throwaway repositories created.
