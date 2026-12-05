verdict: fixed

## Parent changes

## Fixes

- `0c3dfffa0` fixes `TestArea/AnotherAreaHubsProcessesGetNoMoreThanDeliveryFromTheDaemon`, which timed out at 90s waiting for the survivor's answers.
  It started its script with `setsid sh <script> &` from a pane that exited at once,
  and a non-interactive shell's background job stays in the pane's process group until `setsid` moves it,
  so a pane that ended first could hang the script up before it ran.
  On an unchanged rerun this subtest passed and `TestArea/APaneBootsAKilledServerAgain` failed the same way, since it uses the same pattern.
  A new test helper, `detachScript`, makes the pane wait for a marker written from the script's new session before the pane ends.
  The three subtests that started a detached script now use it.
  No assertion changed.
  Two local tier-2 runs of `./internal/areacli` both pass, and the gate logs show all three subtests ran and passed.
  The task's own changes do not touch `internal/areacli`.
