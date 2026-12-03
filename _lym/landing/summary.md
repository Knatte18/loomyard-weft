# Stop typing /color, and judge only rm's arguments in the rm guard

lym typed `/color <name>` into every Claude session it started, and the orch watcher typed it again after each context cycle,
so the command showed in every session's transcript.
Reed's status line already colour-codes each strand, so the typed command is removed.
Reed's segment colours stay.

The computed-path `rm` guard refused a command that removed literal paths when a `$` stood anywhere else in it.
It now reads only the `rm` command's own arguments.

Closes #381

## Session colour

- Shuttle types no colour at startup.
  `Engine.ColorSequence` and both engines' implementations, `Runner.TypeColor` and `Spec.ColorByCaller` are removed.
- The orch watcher queues no colour when it binds to a session, and the reload sequence starts at its plugins step.
  `Session.StrandColor` and the `color_strand` and `color_launched_at` state fields are removed.
- Creel's `color` command is removed from the closed command set.

Two cases cover what an older binary left on disk:

- An orch state resuming at the removed colour step (`-3`) loads at the plugins step,
  with the pending inject and its first-queue time cleared.
- A queued command inject outside the closed set is journaled expired at the first probe that reaches it, and nothing is typed.
  Requeued, it would head the receiver's queue until its time to live ran out.

## rm guard

The `computed-rm` row now matches one pattern, `computedRmPattern` in `internal/shellguard/computedrm.go`.
Its scan starts at an `rm` in command position
and stops at an unquoted separator, a newline no backslash continues, or the end of the enclosing `-c` script.
A variable or substitution outside quotes, or inside a string the shell expands, is refused.
One in an earlier or later command, or inside a single-quoted argument at the top level, passes.

`xargs rm` passes even when another part of the command uses `$`.
`find -delete`, script files and the special parameters `$$`, `$?`, `$#` and `$!` pass too.

## Creel: a reaped peer

This change is separate from the two above.
When `SO_PEERPIDFD` answers `EINVAL` or `ESRCH`, `readPeer` now returns a peer marked as reaped, and `gone` reports it as exited.
Before, `readPeer` returned an error for either answer.

## To check by hand

- The reaped-peer change in `internal/creelengine/peer_linux.go` belongs to neither the colour removal nor the `rm` guard fix.
  Decide whether it should land with them.
- The tests that need a live Claude session were not run against this change,
  including the paste probe in `internal/shuttlecli/smoke_paste_test.go`, which now pastes `/reload-plugins`,
  and `TestSmokeCreelClaudeStrand`, which no longer sends a colour command.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
