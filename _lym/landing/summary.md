# Rebuild the tenter wrap of every line reed replays

A reed resume, or a relaunch of a strand whose pane is gone, replayed the strand's stored `cmd` or `resumeCmd` from `<worktree>/.lym/reed.json` exactly as written, in a pane shell outside every tent.
A confined session can write that file, since the lym verbs it calls write it.
So it could drop the tenter wrap from its own line, or add steps after the wrap, and run unconfined at its next revival.

## What changes

- `tenting.Unwrap` reads a POSIX pane line that opens with the start `Confinement.Line` writes, with any tenter path, config directory and `--set` placeholders.
  It returns the inner line followed by whatever runs after tenter.
  A line that does not open with such a start comes back unchanged.
  It joins `pattern/PATTERN-sole-parsers.md` as the sole parser of that line.
- `shuttleengine.RevivalWrap(dirs, worktreeRoot, paneDir)` is the rewrite a revival applies last.
  It removes any wrap the stored line opens with, then wraps the line again from `shuttle.tenting` and the hub's `_tenter/` policy, both read at that revival.
  The wrap follows the same rules as a fresh launch: a check start of tenter from the pane's directory comes first, a refused start or a shuttle config that does not load is an error, and missing layers are logged at Warn.
  With the switch off, or on with no tenter installed, the line runs without its stored wrap, as a fresh launch's line would.
- `reedengine.Engine.SetRevival(filter, wrap)` replaces `SetRevivalFilter`.
  The existing filter, the remote-control strip, still runs first and the wrap runs last; a wrap error launches nothing and fails the resume or relaunch.
  Both revival paths, `Resume` and the `--if-absent` relaunch in `AddStrand`, go through the new `launchRevivedLocked`.
- The three callers that revive strands install the wrap: `reedcli`, `areacli`'s session boot and `battencli`'s resume.
  Each passes the worktree root and the anchor as the pane's directory, the same pair a hub `Runner` uses.

## Design decisions

- Of the two remedies the issue offered, this change takes the first: rebuild the wrap at every revival.
  The alternative was to store the unwrapped line and wrap it at start.
  Every field of `reed.json` stays editable by the session, so neither the stored line nor any stored "tented" mark can decide what runs outside tenter.
  The wrap is therefore rebuilt from config the session cannot write, and the file format stays as it is.
  Lines stored before this change still hold a wrap; removing it before wrapping again keeps tenter from starting inside tenter.
- While the switch is on, the whole replayed line runs inside tenter.
  That includes steps after the session that a fresh launch keeps outside, such as the marker write and `lym reed remove` that end an opened session's strand.
  Only a trailing `exit` of the pane's shell stays outside.
  Anything the stored line runs after tenter could be the session's own edit, so none of it is trusted.
- The wrap applies to every revived strand, since no stored field can be trusted to exempt one.
  The status strand and the orch's runs strand run lym's own commands outside tenter when first added.
  After a revival with the switch on, they run inside tenter until their owners replace them.
- Unwrapping the inner line and appending the tail runs both in one `sh -c` where the session ran in its own.
  The two differ only for an inner line that exits its shell early.
- `lifecycle.go` and `battencli/wire.go` are at their file-length caps, so the call sites keep their line counts.

## Tests

- `TestUnwrap` (tenting, tier0): reading a wrap with placeholders and a config directory, keeping what follows tenter, and leaving alone a line with no start, an unclosed quote, or a start after another command.
- `TestRevivalLine` (shuttleengine, tier0): a stored line whose wrap was dropped runs in tenter, a stored wrap is replaced and not nested, steps after a stored wrap run inside tenter, the switch off and a missing tenter run the line without its wrap, and a refused start replays nothing.
- `TestRevivalCmd` (reedengine, tier0): the replayed line is the resume command, else the command, filtered and then wrapped, and a wrap error replays nothing.

## Merge danger

**Door:** two-way
**Blast radius:** reed
