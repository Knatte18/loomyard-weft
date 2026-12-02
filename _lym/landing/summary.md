# Read reedengine's tmux answers from real tmux, not hand-typed scripts

`internal/reedengine`'s tests drove a `fakeTmux` whose listings, formats and options were typed by hand.
`pattern/PATTERN-test-stand-ins.md` allows a stand-in for tmux only when it answers recordings of the real thing,
so a hand-typed answer can drift from what tmux prints while the test keeps passing.
This change moves the cases that check how reed reads tmux's answers onto a real tmux server in the tmux tier (`tier2`),
and keeps `fakeTmux` only where real tmux cannot be driven into the case.

## What moved

Each moved case builds its sessions, windows, panes, titles, options, dead panes and attached clients on a real server,
reads every pane id, window id, pid and generation stamp back from tmux, and asserts what reed parsed from tmux's own output.
The moved areas:

- the server-wide pane listing and the liveness it reports per strand;
- the pane generation adoption, the binding reconcile's cross-session lookup, the state load's repairs, `Status`, `MarkRetiring`;
- strand adds (if-absent, dead holders, dormant strands), pane resolution across sessions, `RemoveStrand`, the shell-window move-out;
- `OpenWindow` over live, dead and hidden namesakes, the strand window target, the shell window check, the group window and Selvage splits;
- session listing and reap, `Down`'s discover stop, ending a session by name, the revival trigger;
- `ClientAttached`, the attach's relevant-window choice and multi-client size warning, the boot window log;
- the remote-control client read and pane mark, the follow selection;
- name repair over titled panes, the op lock's re-pin of an older build's bindings, the boot guard's identity and candidacy, the capability probe's call order.

A case an existing tier2 test already pinned was deleted rather than moved.

## What stays on the fake

`fakeTmux` keeps three kinds of case, now named in its file header:

- an injected failure, such as a refused `set-option`, a `list-clients` that fails after `has-session` succeeds, or an `EAGAIN` fork;
- an answer real tmux never gives, such as psmux's silent split, a foreign version string, or a malformed listing line;
- a case that asserts only the calls reed sends and reads nothing tmux answers.

On a real server, `recordTmuxCalls` installs the fake with no script and forwards every call,
so a moved case can still assert the calls reed made while tmux answers them.

## Fixture

`newSharedServerEngine` (`internal/reedengine/realtmux_helper_test.go`) binds an engine to a fresh session on the package's shared tmux server.
The session's name is unique to the test.
A case that kills a server, writes a server-global option it then reads, or asserts the whole session set boots its own server instead.

## A defect the move found

The shell window check recorded and cleared its failure episode with `set-option -t =<name>`.
`set-option` takes a pane target, which refuses a bare `=<name>` ("no such session"),
so on a real server the episode option was never set or cleared; only a Debug line showed it.
The fake accepted the call, which hid the defect.
`windoworder.go` now uses the `=<name>:` form, and the package doc states the rule.

## Design decisions

- A case that only asserts the calls reed sends stays on the fake, since it checks no answer from tmux.
  This includes cases whose plumbing scripts a listing the assertion never reads.
- `TestProbeCapabilityLocked_RunsVersionThenListCommandsThroughTmuxCmd` runs in tier2 although it asserts only the calls reed sends,
  since a probe that bypasses `TmuxCmd` makes no call the recorder sees.
- Assertions on tmux's own error wording were dropped where tmux versions differ (`can't find pane` against `no such pane`);
  the moved tests pin reed's part of the message.
- The status test's engine pane is a shell pane that runs a long-running foreground command (`foregroundPaneCommand`).

## Time

The tmux tier's run of `internal/reedengine` (`lym gate test --tier 2 ./internal/reedengine`), the package's elapsed time in each run:

| Run | Package elapsed | Load average (1, 5, 15 min) |
|---|---|---|
| Before, unchanged base | 39.8 s | 20.4, 29.3, 26.5 |
| After, tree before the last test-only fixes | 53.3 s | 40.3, 35.5, 35.4 |

The growth of 13.5 s is under the 30 s cap.
The machine ran other work throughout, and the load average in the after run was about double the before run's,
so the figures carry that load.
The after run predates the last test-only fixes (header, order and subtest cleanups); no run was made on the final tree.

## To check by hand

- `TestListServerPanes_ReadsAServerThatIsNotRunningAsNoPane` in `serverpanes_integration_test.go`:
  its `AServerKilledAfterItStarted` row may list panes before the killed server is gone, so confirm the row does not race the kill.
- The set path of the shell-check-failed option, fixed in `windoworder.go`, has no test that fails on the old `=<name>` target.
  Only the clear path is covered, by `TestEnsureShellWindow_ASucceedingCheckClosesAnOpenFailureEpisode` in `windoworder_integration_test.go`;
  confirm whether a regression test for the set path is wanted.
- Run `lym gate test --tier 2 ./internal/reedengine` on the final tree; the tmux tier is not part of the checks run before merge.

## Merge danger

**Door:** two-way
**Blast radius:** reed
