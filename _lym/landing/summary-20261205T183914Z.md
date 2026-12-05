# tmuxrec: session-ends waits until the listing also reads the strand dead

`TestRecordings_RealTmux/session-ends` failed now and then over real tmux.
Every failure had the same diff:
at the `ended` step, reed's status read the strand dead while the server pane listing in the same reading read it live.

## Cause

A scenario reading lists the server's panes first and reads reed's status second.
The `session-ends` poll stopped as soon as the status read the strand dead.
When the pane's process ended between those two reads,
the kept reading held a listing taken before the end beside a status taken after it.
That failed both `checkListingAgrees` and the comparison with the stored recording, whose `ended` reading has both reads dead.

## Change

In `internal/testkit/tmuxrec/scenarios_test.go`, the poll now stops only once the listing and the status both read the strand dead.
A pane whose process has ended stays dead, so the wait still ends within its poll limit.
The stored recording is unchanged: its kept `ended` reading already has both reads dead,
and the replay answers the poll's reads the same way as before.

## Design decisions

- No new test fails before this fix.
  The race lives in the test scenario's own poll, so the only test that shows it is the real-tmux case,
  and it shows it only under rare timing.
  A recording made by hand to hold the race would be an invented stand-in rather than a real recording.

## Merge danger

**Door:** two-way
**Blast radius:** tmuxrec
