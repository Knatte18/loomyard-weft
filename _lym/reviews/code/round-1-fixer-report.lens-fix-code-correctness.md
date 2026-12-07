```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (the ssh command and comments in `survey_linux_test.go`).

**1. BLOCKING: `internal/areacli/survey_linux_test.go`, `gitNetwork`, `ssh -F "$HOME/.ssh/config"`**

Inside the area this ssh command exits before it connects.

- The area does not grant `~/.ssh/config`. The report says so (question 5: "`~/.ssh/config` is not granted"), and the only `~/.ssh` file named in `internal/areaengine` is `KnownHostsFile` (`ruleset.go:94`).
- The rig writes that file in `newSurveyWalk`, so ssh's open of it fails with `EACCES`.
- OpenSSH treats a `-F` file it cannot open as fatal (`Can't open user config file …: Permission denied`, exit 255). This is from OpenSSH behaviour I know, not from a run here.

The effects on a walk inside the area:
- The ssh step no longer reaches `known_hosts`, the key files, DNS or GitHub on port 22.
- It records a new `$HOME/.ssh/config` denial that is an artefact of the test.
- The step's `ok` result looks only at `fetch=0` and `https=0`, so nothing flags the loss.

It also makes the new report sentence misleading ("a new walk does not reproduce the `$REALHOME/.ssh` rows"): the rows would be gone because ssh never gets that far.

The `ssh -G` check used `-F /dev/null`, which the area allows, so it did not exercise this.

A possible fix is `-F /dev/null`, which still ignores the real user's and the system's config. The area must be able to open `/dev/null`, and the report's devices row says it can.

**Otherwise no findings:**
- `$HOME` in the pane is the rig home in both the walk and the shakedown (`pane-env.txt`).
- The Go string concatenation and shell quoting are sound.
- The one caller, `runSurvey`, is unaffected.
- No test or assertion was added.

Tool calls (1 of 6):
- One Bash call: grepped `internal/areaengine` for the `~/.ssh` grants and read `HOME` and `SSH_AUTH_SOCK` from one walk's and one shakedown's `pane-env.txt`. My context held neither.

I created no throwaway repositories.
