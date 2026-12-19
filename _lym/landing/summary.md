# Fix the flaky Ctrl-C subtest of the reedcli Selvage smoke test

`TestSmokeSelvage/SurvivesCtrlCAtIdlePromptAndKillsOnlyAForegroundJob` failed on a first run under load and passed when run again.
The test typed into Selvage's shell before the shell could act on what it typed.
Its failures showed two causes:

- After the Ctrl-C at the idle prompt, bash discarded the first key typed while it still handled the interrupt,
  so `echo SURVI""VED` ran as `cho SURVI""VED` and the pane never showed `SURVIVED`.
- The Ctrl-C to the foreground job landed before the shell's forked child had exec'd `sleep 300`.
  The process it reached survived it, and `sleep` ran on.

The fix changes the test only:

- The survival line is typed again until the shell answers it, within the same 10-second limit.
  A dead shell never answers, so the check keeps its strength.
- The Ctrl-C to the job waits until tmux's `#{pane_current_command}` for Selvage's pane reads the job's command,
  which means the job owns the terminal's foreground and has exec'd.

## Design decisions

- On Windows the job is a pwsh like Selvage's own shell, so the foreground name cannot tell them apart;
  there the wait stays on a new descendant process alone.
- No test fails on the merge base every time, since both failures depend on scheduling under load.

## To check by hand

- The changed subtest was not run after the fix; the next full runs on the loaded farm host show whether the flake is gone.

## Merge danger

**Door:** two-way
**Blast radius:** `reedcli`
