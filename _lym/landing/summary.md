# Warn when a task body asks its run for a whole run of the tmux tier

A task body could ask its run for a step the run's agents are never allowed to take,
such as `lym gate test --tier 2 --host farm ./...`.
Nothing said so when the task was written, and the refusal came only once the task had started.

`upsert`, `upsert-batch`, `merge` and `promote`, also through `lym board serve`, now add a `warning` naming such a call.
They warn when the task is new, its body changed or it did not already warn of a gate call;
a retitle or relabel of a task that keeps such a call is silent.
The warning gives two ways forward: name the package or the one test whose run counts as the proof,
or move the call into the steps the operator or the hub orch takes.
The filing of a Sketch's scoped tasks judges the calls too, but it notifies the run's parent instead.
That notice can arrive after a filed task's run has started.

Closes #455

## Design decisions

- The write is warned, never refused: the warning and its two ways forward are how the call is rerouted.
  This matches how the board treats steps such as cloning a hub.
- Only the tmux-tier refusal is judged, through the new `gatecli.RefusesRunAgentCall` over the hub's gate config.
  It parses the call's words with the flags of `lym gate test`, so no second statement of the rule exists.
  The board skill and doc comments speak of a call "the gate refuses a run's agents", which reads wider than this.
- Notes, projects and done tasks never warn, and the hardener recipe's exemption for outside-run steps does not apply.
- The outside-steps line and the gate-call line are judged separately,
  so a task that already warned of one still warns when it newly names the other.
- A call in a code span is read to the closing backtick, and one in a fenced block to the end of its line.
  Continued lines are joined and `#` comments cut.
  In running prose the call also ends at the first word that reads as prose.
- A gate config that does not load is logged once and judges nothing; the write goes on.
- The board seams that answer from the worktree layout move from `internal/boardcli/cli.go` to `layoutseams.go`.

## Check by hand

- The raddle filing's board (`openHubBoard` in `internal/loomcli/raddlewiring.go`) now judges gate calls.
  Check the wiring by reading it: no test covers it, and none covers the board CLI's.
- Confirm that a warning, rather than a refused write, is enough for the refused call
  (`refusedGateCallsWarning` in `internal/boardengine/outsidesteps.go`).
- `plugins/ly/skills/board/SKILL.md` now names the gate-call warning and its ways forward; check the wording.
- `addedStepsWarnings` in `internal/boardengine/outsidesteps.go` judges each warning kind on its own;
  check that a kind new to an unchanged body is not silenced by the other.
- The `Steps outside a run` section of `internal/boardengine/doc.go` now covers the gate-call warning; check the wording.
- Check how `gateCallWords` in `internal/boardengine/outsidesteps.go` cuts a call written outside a code span.
  A `<package>` or `$PKG` target in running prose ends the call there, so it can warn although a package is named.
  Its list of value-taking flags, `gateValueFlags`, is kept by hand, and no test pins it to the command's flags.

## Merge danger

**Door:** two-way
**Blast radius:** board
