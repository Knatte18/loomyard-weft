# Study: typing lag through reed and tmux 3.6

Adds the study `docs/research/reed/typing-lag/report.md`, lists it in the research index,
and adds the Linux tmux test it measured with.
No production code changes.

Typing into a Claude Code session through `lym reed attach` lags on Ubuntu 26 with Konsole 25.12 and tmux 3.6a,
while Claude Code under a plain tmux 3.6 server with no config does not.
The study asks which part of reed's server setup adds the lag, and what to fix.

## Findings

- No option, hook or status job reed sets adds a measurable delay to a key's echo.
  Across six repeats of 200 keys per case, reed echoed a key in a median of 0.5 ms and plain tmux in 1.4 ms,
  with overlapping ranges in every case.
  Reed with the mouse off, with eight more sessions and with its 12 status `#()` jobs removed stayed within reed's own spread.
  tmux sent the terminal 1070 bytes per key under reed and 1071 under plain tmux.
- Busy sibling panes do add lag, in plain tmux and reed alike.
  Four hidden windows redrawing at 3 MB/s raised the server's CPU from about 90 ms a case to 1.2 to 1.9 s,
  and a key's p99 to 90 to 900 ms.
- The live hub's tmux server on Neve ran 26 % of a core parsing 7 MB/s of pane output,
  most of it from three Claude Code sessions at work.
  It waited on the run queue for a third of the wall time.
  It runs in the Konsole tab scope it was started from.
  It shares that scope, at the default CPU weight, with `lym` processes using 1.8 cores.
  Each of the 24 agent panes has a scope of its own at the same weight.
  The machine's load stood at 11 to 56 on 12 cores during the study.
- Reed's attach turns on mouse reporting modes 1000, 1002 and 1006, which plain tmux leaves off.
  It does not turn on any-motion reporting.
- None of the tmux 3.5 and 3.6 change-log entries makes reed's options cost more per key than plain tmux.

## The fix the report proposes

Start reed's tmux server in a systemd user scope of its own, with a CPU weight above the default,
through the same transient-unit route reed already takes for each pane's memory-capped scope.
Lowering the agent pane scopes' weight works from the other side.
The report names the trial that should come first:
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
  The report says both.
- **Cases beyond the four asked for.** The test adds a case with eight more sessions,
  and busy cases with hidden windows writing 3 MB/s.
  The busy cases match the output rate measured on the live hub's server.
  The four cases asked for are all present.
- **Repeats.** Each case ran six times in three calls; the busy cases, added last, ran four times.
  Two earlier calls that tried the test out are not counted.
- **tmux 3.6, not 3.6a.** The machine the test ran on has tmux 3.6. No tmux 3.4 baseline took part.
- **No fix made.** This change only measures and reports.
  The fix the report names, and its trial, are left for a later change.

## Merge danger

**Door:** two-way
**Blast radius:** docs
