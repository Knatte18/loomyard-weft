# Run the notice tests over the hub's own creel delivery

The notice tests in `loomcli` and `battencli` ran creel's daemon on `creelfake.Delivery`,
whose strand list each test wrote by hand.
So creel's refusal of a mail to an unknown strand was tested against that list and not against what reed holds.
The `AMailCreelRefusesHaltsAndRecordsNoMailedHead` case of `TestPRReviewGateFailureMail` depends on that refusal.

Both `startNoticeOrch` helpers now run the daemon over the hub's own delivery.
It lists the strands in reed's state, and its reed reads a `tmuxrec` recording in which no session runs.
Every strand therefore reads as not live, and posted mail waits unread in the log the tests read.
Production behaviour is unchanged.

## Design

- `creelcli.NewHubDelivery(hubPath, outside)` replaces `newProductionHubDelivery` and is exported for tests in other packages.
  Each worktree's reed is built with `reedengine.NewOver` and the given `reedengine.Outside`.
  The daemon and `HubStrands` pass the zero value, which reaches the real tmux, process table and user manager.
- `tmuxrec.PlayOutside(t, name, session)` serves a stored recording to a reed the caller builds.
  It binds only the session name, so it suits calls that name no path from the recording's hub.
  It fails the test at cleanup when a call has no recorded answer, or when no call reached the replay.
- Recordings now hold reed's session name as `{session}` instead of `pr-session`, so one recording serves any worktree.
  The stored `session-*.json` recordings are recorded again from real tmux,
  so their diffs also carry what differs between recording runs, such as dates, timestamps, pane ages
  and a window name that reads `bash` where it read `tmux`.
- In `loomcli`, `startNoticeOrch` takes extra strand names, writes them into reed's state and returns nothing.
- The `creelfake.Delivery` row in `docs/research/no-fake-other-modules/loom-landing.md` is marked done for the `loomcli` tests.
  The fake clocks stay.

## To check

- `PlayOutside` skips the calling test on an operating system other than the one the recording was made on.
  The stored recording is from Linux, so the tests that call `startNoticeOrch` skip elsewhere.
  For the cases of `TestPRReviewGateFailureMail` this is no change, since they already replay a Linux recording;
  for the other callers the skip is new.

## Merge danger

**Door:** two-way
**Blast radius:** creel
