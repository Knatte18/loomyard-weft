# Study: typing lag through reed and tmux 3.6

Adds the study `docs/research/reed/typing-lag/report.md`, lists it in the research index,
and adds the Linux tmux test it measured with.
No production code changes.

Typing into a Claude Code session through `lym reed attach` lags on Ubuntu 26 with Konsole 25.12 and tmux 3.6a,
while Claude Code under a plain tmux 3.6 server with no config does not.
The study asks which part of reed's server setup adds the lag, and what to fix.

## Findings

- No option, hook or status job reed sets adds a measurable delay to a key's echo.
  Across 12 measurements of 200 keys per case, reed echoed a key in a median of 0.5 ms and plain tmux in 1.4 ms,
  and every reed case's range overlaps plain's.
  Reed with the mouse off, with eight more sessions and with its 12 status `#()` jobs removed
  overlaps reed's own ranges, with no effect that stands out from the noise.
  A key's echo was 1070 bytes under reed, with one measurement at 1074, and 1070 to 1071 under plain tmux.
- Busy sibling panes do add lag, in plain tmux and reed alike.
  Four hidden windows redrawing at 3 MB/s raised the server's CPU from about 90 ms a case to 1.2 to 1.9 s,
  The median p99 of a key rose from 71 to 359 ms in plain tmux and from 39 to 256 ms in reed.
- The measurements point to the live hub's tmux server being short of CPU.
  That its wait for CPU causes the lag the operator feels, and that its shared scope is why plain tmux did not lag,
  is inferred and not measured.
  The test's plain server, outside that scope, also reached p99s of 216 and 175 ms at load 42 and 43.
- The live server on Neve used 26 % of a core while its read counters rose by 7 MB/s.
  About 4 MB/s of that was pane output, most of it from three Claude Code sessions at work.
  It waited on the run queue for a third of the wall time.
  It runs, at the default CPU weight, in the Konsole tab scope it was started from.
  That scope also holds the hub's `lym` processes, and its processes together used 1.8 cores.
  Each of the 24 agent panes has a scope of its own at the default weight.
  The machine's load stood at 11 to 56 on 12 cores during the study.
- Reed's attach turns on mouse reporting modes 1000, 1002 and 1006, which plain tmux leaves off.
  It does not turn on any-motion reporting.
- None of the tmux 3.5 and 3.6 change-log entries makes reed's options cost more per key than plain tmux.

## The fix the report proposes

Start reed's tmux server in a systemd user scope of its own, with a CPU weight above the default,
through the same transient-unit route reed already takes for each pane's memory-capped scope.
Lowering the agent pane scopes' weight works from the other side.
No measurement covers either change.
The report names the trial that should come before it lands:
read the server's run-queue wait from `/proc/<pid>/schedstat` before and after on a loaded hub,
and have the operator type with agents at work.

## The study test

`docs/research/reed/typing-lag/typinglag_linux_test.go`, `TestTypingLag`, runs only by hand and only on Linux.
It types into a pane program that redraws like Claude Code's Ink renderer, through a pty client.
It attaches the client to a plain tmux server and, through the built `lym reed attach`, to a reed server on a copied fixture hub.
It runs the reed variants in one order and then reversed, with plain tmux first and last,
and logs each case's echo times, bytes, terminal modes, server CPU, server child starts and server read rate.
`typist_test.go` holds the pane programs, which the test binary runs when `TYPINGLAG_TYPIST` names one.

## Design decisions

- **A pty stands in for Konsole.** The test reads tmux's bytes and paints nothing, so Konsole's paint is not measured.
  The stand-in answers no terminal query, so tmux may turn on features toward Konsole that it did not turn on here.
- **No mouse input.** The stand-in sends no mouse report,
  so the mouse-off case measures only the server's side of the `mouse` option.
- **Hub-like load.** The test also measures reed with eight more sessions,
  and plain tmux and reed with hidden windows redrawing.
  The four busy windows write about 3 MB/s together,
  close to the busiest live session's 3.0 MB/s and below the live server's total.
- **Repeats.** The cases without busy windows had six repeats, 12 measurements each.
  The busy cases had two repeats, 4 measurements each.
- **No fix made.** This change only measures and reports.

## To check by hand

- In the report's Verdict, check that the cause of the lag reads as an inference and not as a measured result.
- In the report's Verdict and its "The live hub's tmux server" section,
  check that the server's read counters, which include reaped children's reads, are not read as pane output.
- Not measured: Konsole's paint, a tmux 3.4 baseline, and tmux 3.6a (the test ran tmux 3.6).

## Merge danger

**Door:** two-way
**Blast radius:** docs
