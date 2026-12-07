```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the findings' set searches and check the fix covers every member.

Unchecked findings: none. F2 is decision-class and was not part of the fix.

1. **BLOCKING**: `internal/areacli/survey_linux_test.go:679`, the new `ssh -F "$HOME/.ssh/config"`.
   - **Summary:** inside the area, ssh is likely to exit before it connects, so the walk's ssh step no longer exercises ssh.
   - **Evidence:** the report's design question 5 says "`~/.ssh/config` is not granted". OpenSSH treats an `-F` file it cannot open as fatal ("Can't open user config file"). I know that from OpenSSH's behaviour and did not run it here.
   - **What is lost:** a new walk would see no `known_hosts` read, no agent use and no port 22 connect, only a denial on `$HOME/.ssh/config`. The shakedown, with no area, is unaffected.
   - **Report note:** the added sentence, "restricted to the files under `$HOME/.ssh`, so a new walk does not reproduce the `$REALHOME/.ssh` rows", does not mention this.
   - **Possible change:** `-F /dev/null` still keeps the real user's config out, and the area can open it.

The other sets are covered:
- **F1:** line 679 is the only ssh invocation in the walk.
- **F4:** `denials.tsv` in both walks files `.bashrc` under `beam-start-before-login` (2) and `pane-shell` (1), which matches the new cell.
- **F5 and F6:** I found no stale "Four limits", "each interactive" or other per-daemon figure. Line 31's "over half" agrees with line 279.
- **F3:** the farm test is now in the change description.

Tool calls (3):
- A grep for ssh sites and for the F5/F6 phrases in the report, index and summary, to rerun those searches on the changed text.
- `denials.tsv` for both walks, because my context did not hold the rows.
- `git diff --stat` from the merge base, to list the changed files for F3.

I created no throwaway repositories.
