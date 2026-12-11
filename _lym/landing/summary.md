# reed: rebuild the tenter wrap of every replayed strand line

`reed.json` stores each strand's `cmd` and `resumeCmd`, and a resume or relaunch replayed them as stored.
A tented session can edit that file, so it could drop the tenter wrap and run outside it at the strand's next revival.

A resume or an absent-pane relaunch now treats a wrap read from the file as untrusted.
`shuttleengine.RevivalWrap` removes a wrap the line opens with,
then wraps the line again from the current `shuttle.tenting` switch and the hub's `_tenter/` policy.

What changes at a revival:

- While the switch is on, the whole replayed line runs inside tenter, including any steps after the stored wrap.
  An opened session's end steps therefore run inside tenter after a revival.
  Only a trailing exit of the pane's shell stays outside.
- With the switch off, or on with no tenter found, the line runs without tenter.
- A shuttle config that does not load, or a start tenter refuses, launches nothing and returns an error.
  `Resume` stops at that strand.
- An empty line, or one that only exits the shell, gets no check start and no wrap.

One change reaches fresh launches too.
When the launch script cannot be written and the composed line holds a control character, the launch now fails.
Before, the line was typed into the pane, where a character such as C-u edits it.

## Design decisions

- **No field of `reed.json` exempts a strand from the wrap**, since none can be trusted.
  While the switch is on and tenter is found, a strand that was started outside tenter is therefore revived inside it,
  such as a plain shell, the status strand or the runs strand.
  The status and runs strands then stay tented until their owner next runs and replaces them,
  which a changed binary build or a dead pane makes it do.
- **The wrap is rebuilt rather than left out of the file.**
  `tenting.Unwrap` reads the POSIX shape `Confinement.Line` writes back to the line it runs,
  and is listed in `pattern/PATTERN-sole-parsers.md` as that shape's sole parser.
- **The existing revival filter runs on the unwrapped line**, so an edit cannot break the wrap's quoting.
  `Engine.SetRevivalFilter` becomes `Engine.SetRevival`, whose rewrite may return an error.
- **The launch script stays writable by tented processes.**
  A revived or launched line runs from a launch script at `<anchor>/.lym/reed/launch/<guid>.sh`.
  A tented process of the worktree may still rewrite it between reed writing it and the pane's shell sourcing it.
  Closing this is left to a later change.

## To check by hand

- A revived line runs from a launch script the session can write,
  `<anchor>/.lym/reed/launch/<guid>.sh` (`launchStrandLocked` and `stageLaunchScript` in `internal/reedengine`).
  Rebuilding the wrap does not cover a rewrite of that file before the pane's shell sources it.
  Confirm that this gap is acceptable to merge with.

## Merge danger

**Door:** two-way
**Blast radius:** reed
