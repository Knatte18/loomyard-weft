# Fix TestArea hangup race when detaching processes from a pane

Eleven `TestArea` subtests in `internal/areacli` failed under load and passed on a rerun of the same head.
The cause is a scheduling race in the test, not in the code under test.

The subtests start a long-lived process from a pane with `setsid ... &` and then let the pane end, or kill the tmux server.
`setsid` runs in the background child, so a child that has not yet reached `setsid()` when the pane's shell exits is still in the pane's session.
It takes the pane's hangup and dies, and the subtest that expects it to survive fails.
Under load the child is scheduled late often enough to hit this.

## Change

`areaRig.detachFromPane` in `internal/areacli/area_test.go` starts the command through a small script that runs `touch <stem>.left` and then `exec`s the command.
The pane waits for that marker before it ends, so the command has left the pane's session by then.
Five pane starts in `TestArea` now go through it:
the rebooted-server, server-kill reed, creel-daemon, detached-fill and second-hub survivor subtests.
The `setsid sleep` start made through `rig.detachInto` is unchanged.

Only test code changes.

## Design decisions

- The fix sits in the test helper, with no new test.
  The race depends on scheduling, so no test can fail deterministically on the merge base.
  It was reproduced there in local runs of the `TestArea` tests in `internal/areacli`.
- The marker is written by the script before `exec`, not by the command, so the helper works for any command, including the existing `.sh` scripts that poll for a start file.

## To check by hand

- Run the `TestArea` tests repeatedly under CPU load and confirm the eleven subtests no longer fail on a first run.
  No such repeated run was made for this description.

## Merge danger

**Door:** two-way
**Blast radius:** areacli
