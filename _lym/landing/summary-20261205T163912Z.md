# Area flow: a detached process leaves the pane's session before it ends

`TestArea` in `internal/areacli` failed now and then on its first run and passed on a second run of the same head.
A failing run on the base showed `AKilledSupervisorNeedsAStop` waiting 90 s for one `beam dobby` process.
Another showed `AnotherAreaHubsProcessesGetNoMoreThanDeliveryFromTheDaemon` waiting 90 s for the survivor script's answers.

## Cause

The flow started its long-lived processes from a pane as `setsid <command> &`, and the pane's script exited right after.
The pane's shell leads its session, so when it exits the foreground process group takes SIGHUP.
A background child of a non-interactive shell sits in that group until `setsid()` moves it out.
When the shell exited first, the child died of the hangup.
The dobby, the reboot script, the detached credential fill or the survivor script was then gone,
and every subtest that waited on it, or on what it does, failed.

## Change

- A new helper, `detachFromPane` in `internal/areacli/area_test.go`, writes a script that touches a marker and then `exec`s the command.
  The pane starts that script under `setsid` and polls for the marker before it exits.
  The marker is written only after `setsid()` has run, so the pane never ends while the child is still in its session.
- The five `setsid ... &` pane starts in the flow use the helper.
  The start inside `detachInto` is left as it is: its script stays alive until the test releases it, so the hangup never reaches its child early.

## Design decisions

- The fix stays in the test: the production code behaved correctly, and only the test's way of starting processes raced.
- No test was added that fails before the fix.
  Whether the child dies depends on scheduling, so no test can fail reliably on the merge base.

## Merge danger

**Door:** two-way
**Blast radius:** areacli
