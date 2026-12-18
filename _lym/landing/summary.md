# Keep halt reports whole and run validate-description from any folder

A blocked halt's note (`loom-halt.md`) now quotes the halting producer's own reason, such as an agent's stop report, with its line breaks kept.
Before, a multi-section markdown report arrived as one line, with any code fence of its own inside the note's fence.

`lym loom validate-description` now runs from any directory of the worktree or its records sibling,
including directories above or beside a subdirectory anchor, and checks the same change description from each.
Before, it ran only from the anchored directory.

Closes #503
Closes #502

## Design decisions

- `shedengine.StepResult` and `shedengine.Result` gain a `HaltReport` field:
  the producer's reason, trimmed, with its line breaks kept.
  `Reason` and the status file still hold it on one line, and only the halt note quotes the multi-line form.
- The report stays inside the note rather than in a linked file.
  Its fence is three backticks, or one more than the longest backtick run in the reason.
- `haltnote.Parse` takes the first fence line as the opening fence and ends the reason at the next identical line.
  A binary without this change cannot read the reason from a note whose fence is longer than three backticks.
- `validate-description` uses the same `lymcwd.ResolveInside` resolver as the output-paths verb,
  because it reads only the run's records and takes no path.

## Merge danger

**Door:** one-way
**Blast radius:** loom
