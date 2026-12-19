# reedcli: fix the flaky Ctrl-C smoke test for Selvage

`TestSmokeSelvage/SurvivesCtrlCAtIdlePromptAndKillsOnlyAForegroundJob` could fail on a first run and pass on a rerun.
It sent keys before the shell in the pane was ready to act on them.
The change is to the test only.

- **After the Ctrl-C at the idle prompt:** bash could discard the first key typed while it still handled the signal,
  so `echo` ran as `cho`.
  The test now retypes the survival line until the shell answers, within 10 seconds.
  The line is now `echo SURVI$()VED`:
  no tail of it left by lost leading keys opens a quote or parenthesis that would swallow the next copy.
- **Before the Ctrl-C to the foreground job:** a Ctrl-C sent before the shell's forked child had run `sleep`
  reached a process that survived it, and `sleep` kept running.
  On POSIX the test now also waits until tmux's `#{pane_current_command}` names the job.
  On Windows the job and the shell are both `pwsh`, so it still waits only for a new descendant process.

The failure depends on scheduling under load, so no test reproduces it on every run of the old code.

To check by hand: run the subtest on Windows, where `pwsh` must print `SURVIVED` for the new survival line.

## Merge danger

**Door:** two-way
**Blast radius:** reedcli
