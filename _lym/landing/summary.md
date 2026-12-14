# Warn of a task body asking a gate call the gate refuses a run's agents

A run's agents may not start a whole run of the tmux tier:
under the `go` scoper, `lym gate test` refuses a run agent's call that lists tier 2 and names no package, with or without `--host farm`.
A task whose body asked its run for such a call, such as `lym gate test --tier 2 --host farm ./...`, was filed without a word,
and its run met the refusal only after it started, with no way to do the step as written.

A board write that leaves a task whose body asks its run for such a call now warns, the same way it warns of a body naming cloning a hub or hub-wide config.
The warning names each refused call and two ways forward:
name the package or the one test whose run counts as the proof,
or move the call into the steps the operator or the hub orch takes.
It applies to `upsert`, `upsert-batch`, `merge`, `promote` and the tasks a split files, and to the board server's writes, since they share the write report.

## Design decisions

- **The gate judges, not the board.**
  `gatecli.RefusesRunAgentCall` parses a call's words with the `test` command's own flag set and runs the existing `tmuxTierRefusal` on the result,
  so the warning cannot drift from the refusal: a flag's value such as `farm` in `--host farm` is not taken for a target,
  and a hub under another scoper, or one whose tier 2 command takes no targets, gets no warning.
  `boardengine` cannot import `gatecli`, which imports it, so the judge reaches the board through a new `Config.GateCallRefused` seam that `boardcli` fills.
  `boardcli` loads the hub's gate config once, on the first judged call; a config that does not load is logged and judges no call, since the write goes on.
- **A warning, not a refusal.**
  The board already warns rather than refuses for the steps a run's session is refused, and the operator may still mean the call as their own step.
- **What counts as a call.** Each `lym gate test` in the body is read up to the end of its code span or its line.
  A call written in running prose with words after it may read those words as targets and stay silent; a call in a code span, the usual form, reads exactly.
- `addedStepsWarnings` now takes the task's whole warning from one function, `Board.stepsWarning`, so the once-per-body-change rule covers both warnings alike.
- One blank line in `internal/boardcli/cli.go` was dropped to make room for the seam's line, since that file's length may not grow.

## Tests

- `TestRefusesRunAgentCall` (gatecli) pins how words reach the refusal: a `--host` value and words after `--` are no target, a `--tier` list, the `=` form and `--upto` reach the tier, and words that do not parse refuse nothing.
- `TestStepsWarningNamesAGateCallTheGateRefusesARun` (boardengine) drives the real `gatecli.RefusesRunAgentCall` through a board upsert: a whole-tier call in a task body warns with the exact text, while a call naming a package and a note are silent.

## Merge danger

**Door:** two-way
**Blast radius:** board
