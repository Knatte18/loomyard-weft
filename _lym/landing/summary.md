# Study: tmux polling against tmux control mode

Adds the study `docs/research/tmux-control-mode-probe.md`, lists it in the research index, and adds the tmux test it measured with.

## Findings

- Every tmux command is a fresh `tmux` client process; no code uses control mode, `pipe-pane`, `wait-for` or `set-hook`.
- Most timed reads are reed's status read, six tmux processes.
  A run's wait loop makes one every 10 s (36 processes a minute per strand), the orch watcher one every 2 s (180 a minute),
  and the watchdog, creel and the tmux status bar add smaller timed reads.
  In a hub with one orch and three agents the orch watcher makes 180 of about 300 tmux processes a minute.
- Measured on a hub-like server with four busy strand panes, two runs per arm:
  the polling arm started 250 tmux processes in 50 s for 733 to 752 ms of client CPU;
  one control-mode client used 3 ms.
  Server CPU overlapped between the arms, 250 to 290 ms polling against 210 to 260 ms with control mode.
  The control client read 3.3 times the bytes, since it receives all pane output.
- Verdict: a control-mode client per hub server does not pay for the CPU it saves;
  it pays as the base of a graphical front end or for reactions faster than a timer.
  The report lists what such a front end needs, and two cheaper levers:
  the orch watcher's 2 s full status read and the bindings stamp read on every reed operation.
- psmux 3.4.0 supports `-C` and `-CC` and most notifications, with one session per server,
  no `pipe-pane` in control mode, and a disconnect for a client that stops reading for 5 s.

## Design decisions

- The measuring window is 50 s, not the 60 s first planned:
  a 60 s window with its warmup and setup ran past a test package's 60 s time budget,
  which would have re-run each arm and failed each run. The report says so.
- The test lives in its own package beside the report and carries `//lym:only darn-write`.
  No gate key that runs tmux tests then reaches it, and each one-minute arm runs only by hand.
- The polling arm replays lym's tmux argv at their default intervals rather than driving reed itself,
  so it measures the tmux cost alone; lym's lock and state file reads around a status read are left out, as the report states.

## Merge danger

**Door:** two-way
**Blast radius:** docs
