# Prove the kwinplace session-bus back channel live

`kwinplace-no-use-followup-7ae50c` · Task · enhancement, reed · running · Code-Burler-Review

## Aim

Prove live that KWin's `callDBus` reaches the exported `org.loomyard.KWinPlace.Report` method,
the session-bus back channel kwinplace-no-user-journal landed without a live run.
Its arbiter accepted that gap (finding F3 of round 1 at Code-Bouncer),
relying on the journal fallback the decision record keeps.

## Who runs what

The writer cannot reach the session bus or a live KWin session from its pane, so the operator runs the trials from a host shell:

1. On a Plasma 6 Wayland desktop, from the lym repository checkout on `main` after the landing:
   `lym gate test --tier 3 ./internal/kwinplace -- -run TestContract_TheRealKWinAnswersAsRecorded`
2. On the domain-user machine whose UID sends KWin's script markers to the system journal (issue #445),
   after updating lym there: `lym reed retile` in a hub with live panes, and whether the panes tile.

Cap: one run of each, no repeats.
The writer asks the operator for each run, waits for the output pasted back,
and commits a report of what was run, where, and what it answered.
The writer runs neither command itself and changes no code;
a failure becomes a bug note naming the output.
