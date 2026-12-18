# Keep halt-note reports whole; validate-description from any folder

Closes #503
Closes #502

## Halt note keeps an agent's stop report intact

A run that halts `blocked` because an agent handed back a multi-section markdown stop report wrote that report into `loom-halt.md` on one line.
Headings, lists and tables ran together.
A fence inside the report also closed the note's own three-backtick fence early.

The report lost its newlines in `internal/shedengine`, not in the note code:
`stuckReason` puts a halting Stuck's reason on one line,
and the step and run results passed on only that form.
That stays as it is for the status file, the pane's wait line and `Reason`, which all need one line.
Both results now carry a second field, `HaltReport`: the producer's reason, trimmed, with its line breaks kept.
It is set only on a blocked halt at the Stuck verdict's own row.
The loom halt hooks under `step` and `run` quote `HaltReport` in the note when it is set, and the one-line reason otherwise.

`internal/haltnote` now fences the reason with one more backtick than the longest backtick run inside it, with three as the minimum.
So a report's own fenced block stays inside the note's fence.
`Parse` takes the first line made only of backticks as the opening fence and reads the reason up to the next line equal to it.
A reason with line breaks, or with fences of its own, reads back whole.
Notes written before this change, with a three-backtick fence and a reason on one line, parse as before.

## `lym loom validate-description` runs from any folder of the worktree

`validate-description` used the strict anchor gate, so it refused to run from a subfolder of the worktree.
The verb reads only the change description and the landing config and takes no path from its cwd.
It now resolves its worktree from any directory of the worktree or its records sibling, the way `output-paths` already does.
The choice of resolver per verb now sits in one place, `cwdResolver` in `internal/loomcli/arm.go`.
The pre-run's config reconcile and arming both use it, so the two can no longer choose different resolvers for a verb.
`validate-description` no longer refuses from inside the worktree, so its refusal text needed no change.

## Design decisions

- The one-line reason stays in the status file and in `Reason`.
  The full report travels beside it in its own field,
  so readers that build a single status line from `Reason` stay as they are.
- The halt note keeps the report inline with a longer fence and does not move it to a separate file.
  The note stays one self-contained record, and its parser still reads the reason from it.

## Checks not run here

- Halt a darn run on purpose with a multi-section stop report, and check that `loom-halt.md` shows its headings and lists on their own lines.
- Run `lym loom validate-description` from a subfolder of a worktree.

## Merge danger

**Door:** one-way
**Blast radius:** loom

A halt note written with a fence longer than three backticks does not parse correctly with an older parser.
Reverting this change leaves such notes on disk for that parser.
