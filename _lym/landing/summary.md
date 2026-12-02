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

A case an existing tier2 test already pinned was deleted rather than moved; each such deletion names its covering test in its commit.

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
- Assertions on tmux's own error wording were dropped where tmux versions differ (`can't find pane` against `no such pane`);
  the moved tests pin reed's part of the message.
- The status test's engine pane is a shell pane that execs a long-running command,
  since a pane run through a link named `claude` never read as `claude` in the foreground.

## Time

The tmux tier's run of `internal/reedengine` (`lym gate test --tier 2 ./internal/reedengine`), the package's elapsed time in each run:

| Run | Package elapsed | Load average (1, 5, 15 min) |
|---|---|---|
| Before, unchanged base | 39.8 s | 20.4, 29.3, 26.5 |
| After, final tree | 53.3 s | 40.3, 35.5, 35.4 |
| After, one commit earlier (one subtest failed) | 39.2 s | 27.8, 32.3, 34.5 |

The machine ran other gates throughout, and earlier recorded runs of this package varied from 20 s to 120 s under load,
so the difference is within that noise.
The final run's 13.5 s growth is under the 30 s cap.

## Merge danger

**Door:** two-way
**Blast radius:** reed
