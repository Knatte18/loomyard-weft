---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed options leave ssh reading the real user's ~/.ssh/config, whose IdentityFile lines add to the list, so the command also passes -F /dev/null."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed bullet says a split fork loses its child, but neither walk split a fork or a denied call; the bullet names the lines that were split."
---

## What changed

Commits `3ed1ad455` and `4c914a617`.

- **F1** (`internal/areacli/survey_linux_test.go`): the ssh command passes `-F /dev/null`, `IdentitiesOnly=yes`,
  and the identity and known-hosts files under `$HOME/.ssh`. The comment at the agent socket is rewritten.
  The report's rig section says that a new walk reproduces neither the `$REALHOME/.ssh` rows nor that command's read of
  `/etc/ssh/ssh_config`.
  `ssh -G` with these options listed the one identity file and known-hosts file given.
  The walk and the shakedown were not run again, so the new command has not run against GitHub or inside an area.
  `go vet ./internal/areacli` passed; the package holds no tier0 test.
  The review's premise holds: every shakedown run's `git-network.txt` shows a successful GitHub authentication.
- **F3** (`_lym/landing/summary.md`): added the farm test's lease release and its reason.
  The reason is from `_lym/kept/gatefix/Darn-Write-6-0/verify/reply-1.md` and its `report-1.md`.
  `lym loom validate-description` passed.
- **F4** (report): the `~/.bashrc` row's step cell names `beam-start-before-login` and `pane-shell`.
- **F5** (report): states how the creel daemon's share was counted.
  A recount from both raw traces gave 1,858,729 and 1,478,283, which agrees with the report's figures.
- **F6** (report): added the split-lines row and a fifth limit.
  In the raw traces the split lines are unreturned `waitid` calls, `???` calls in walk 1,
  and in each walk the second half of the attach client's `execve` of `tmux`.

No test or assertion was added or changed, so there was nothing to red-check.

## Self-check

- fix-code-correctness, BLOCKING (`-F "$HOME/.ssh/config"` makes ssh exit inside the area): fixed.
- fix-proposal, BLOCKING (same): fixed differently, with `-F /dev/null` in place of the proposed `-F none`.
- fix-affected-set, BLOCKING (same): fixed.
- fix-consistency, LOW (the rig sentence omits the system config no longer read): fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
