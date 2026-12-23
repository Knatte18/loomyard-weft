# tmuxrec: remove the session-ends recording

`internal/testkit/tmuxrec` held a `session-ends` scenario, in which the process of a session's pane ends before the session is stopped.
No test outside the package plays its recording, so the scenario and `testdata/session-ends.json` are removed.
The other recordings are unchanged, and no production code changes.

Design decisions:

- The code only that scenario used goes too: the `endProcess` and `wait` fields of `world`, `paneEndPolls` and `paneEndPoll`.
  That left `world` with the session alone, so the type is removed and a scenario takes the `*tmuxrec.Session` itself.
- `TestRecordings_Replay` and `TestRecordings_RealTmux` each lose their `session-ends` subtest.
  With it goes the only recorded check that the server-wide pane listing and the strand table agree on a strand whose process has ended.
  The integration tests of `internal/reedengine` still drive panes whose process has exited over real tmux.

`TestRecordings_RealTmux` needs a tmux server and was not run by hand for this change.

## Merge danger

**Door:** two-way
**Blast radius:** tmuxrec
