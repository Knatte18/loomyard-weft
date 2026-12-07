# Study: tmux polling against tmux control mode

Adds the study `docs/research/reed/tmux-control-mode-probe/report.md`, lists it in the research index,
and adds the Linux tmux test it measured with.
No production code changes.

The question is whether a tmux control-mode client (`tmux -C`) per hub server would pay,
compared with the timed reads lym makes today, each in a fresh `tmux` process.

## Findings

- Most timed reads are reed's status read, six tmux processes.
  A run's wait loop makes one every 10 s and the orch watcher one every 2 s.
  The watchdog and creel add other timed reads.
  In a hub with one orch and three running agents, the orch watcher is the largest steady caller,
  with 180 of about 300 tmux processes a minute.
  Two waits can add more, read from the code and not measured:
  about 190 a minute per pending gate entry, and about 84 a minute for a run held for a reply.
- Measured on a tmux server with four busy strand panes, two runs per arm:
  the polling arm started 252 tmux processes in 50 s for 648 to 729 ms of client CPU,
  and one control-mode client used 2 to 3 ms.
  Server CPU overlapped between the arms: 170 to 180 ms with polling, 140 to 200 ms with control mode.
  The control client read 3.3 times the bytes, since it receives all pane output.
- Verdict: the CPU saved does not justify a control-mode client.
  Control mode pays as the base of a graphical front end, or for reactions faster than a timer.
  The report lists what such a front end needs.
  It also names two cheaper levers: the orch watcher's 2 s status read, and the bindings stamp read on reed operations.
- psmux 3.4.0 supports `-C` and `-CC`, with one server per session by default.
  Its control mode has no `pipe-pane`, and without `pause-after` it disconnects a client that stops reading for 5 s.

## Design decisions

- Each arm measures for 50 s, not the planned 60 s:
  a 60 s window with its warmup and setup ran past a test package's 60 s time budget.
- The test has its own package beside the report and runs only by hand, one arm per call.
  The report gives the command.
- The polling arm replays the tmux arguments of lym's reads at their default intervals instead of driving reed.
  It measures the tmux cost alone, without reed's operation lock and state file reads.

## To check by hand

- The pane-title repair's process count: five tmux processes per read,
  in the report's table of timed reads and in `nameRepairRead` in `probe_linux_test.go`.
  An earlier draft counted three; compare with `repairNames` in `internal/reedengine/namerepair.go`.
- The report's `set-hook` statement, under "Timed tmux reads, from the code": reed sets two hooks, neither on Windows.
  An earlier draft said no code uses `set-hook`;
  compare with `internal/reedengine/windowsize.go` and `internal/reedengine/ownwindow.go`.
- The psmux findings come from its documentation and source at commit `05764f18`. Nothing was run on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** docs
