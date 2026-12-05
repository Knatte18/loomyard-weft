# tmuxrec: session-ends waits until the listing also reads the strand dead

`TestRecordings_RealTmux/session-ends` failed once in a tier2 run over real tmux and passed on a second run of the same head.
The scenario races with the pane's own process ending.

## Cause

A scenario reading lists the server's panes first and reads reed's status second.
The `session-ends` poll stopped as soon as the status read the strand dead.
When the pane's process ended between those two reads,
the kept reading held a listing taken before the end beside a status taken after it.
That reading no longer agrees with itself, and it differs from the stored recording, whose `ended` reading has both reads dead.

## Change

In `internal/testkit/tmuxrec/scenarios_test.go`, the poll now stops only once the listing and the status both read the strand dead.
A pane whose process has ended stays dead, so the wait still ends within `paneEndPolls`.
The failure message now says that both reads are awaited.
The stored recording is unchanged: its kept `ended` reading already has both reads dead.

## Design decisions

- No test is added that fails before this fix.
  The race lives in the test scenario's own poll, so the only test that shows it is the real-tmux case,
  and it shows it only under rare timing.
  A recording made by hand to hold the race would be an invented stand-in rather than a real recording.

## To check by hand

- Run `TestRecordings_RealTmux/session-ends` repeatedly over real tmux to confirm the flake is gone; that was not run.

## Merge danger

**Door:** two-way
**Blast radius:** tmuxrec
