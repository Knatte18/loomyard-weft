# Refuse rulings that ask for changed work at the Describe row

`lym loom decision rule` accepted a call for changed work while a run stood at Describe.
The agents at that row cannot edit the work, and the run goes back from it to no writer,
yet the live agents were told to act on the ruling as their parent's instruction.

At the Describe row the command now does this:

- Without `--no-change` it refuses, writes nothing and names the way forward:
  file the change as a board note for a new task.
- With the new `--no-change` flag, for a call such as accepting a gap, it records the ruling and notifies no agent.

Both hold whether or not the task's scope is closed.
Every other row behaves as before, and the flag changes nothing there.

The command cannot tell from the text of a call whether it asks for a change,
so the row decides, and `--no-change` is taken on the caller's word.
PR-Review still takes any ruling and notifies, because it has fixers that can act on one.
The row rule is `JudgeRulingRow` in `internal/loomcore`.

The Describe limit is now stated in the help of `decision`, `decision rule` and `parent-review answer`,
in the refusals of a closed scope and of a parent-review answer,
in `docs/overview.md` and in the run-calls spec.
The lead-in sentence under the landing's `## Rulings` heading now reads "The rulings made on the run:",
since a ruling recorded at Describe need not follow a closed scope.

To check by hand:

- `decisionRuleVerb` in `internal/loomcli/ruling.go`:
  the Describe row must be judged before the open-scope refusal,
  so that a run at Describe with an open scope is not told to record the call with `decision add`.

## Merge danger

**Door:** two-way
**Blast radius:** loom
