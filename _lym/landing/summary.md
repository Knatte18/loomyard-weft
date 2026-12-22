# Refuse a ruling that asks for changed work at Describe

`lym loom decision rule` recorded any call made on a closed scope and told the run's live agents to act on it.
At the Describe row those agents write and review the change description and cannot edit the work,
so a ruling that asked for a change could only mislead them.

At Describe the verb now refuses.
Its way forward is a board note for a new task when the call asks for a change to the work.
A call that asks for no change, such as accepting a gap, passes with the new `--no-change` flag:
it is recorded and committed as before, and no agent is notified.

Design decisions:

- The row decides, not the text, since the verb cannot tell whether a call asks for a change.
  The caller says so with the flag.
- PR-Review has fixers that can act on a ruling, so it and every other row take rulings as before.
  The flag changes nothing there.
- At Describe a recorded call notifies no live agent at all, not only the description's writer and reviewer.
  The length limit on `--call`, which exists for the notice, does not apply there either.
- The rule is `JudgeRulingRow` in `internal/loomcore`.
  `TestJudgeRulingRow` is a new top-level test, because no test of that package covered which rows take a ruling.
  The verb's own behaviour is covered by new rows in `TestDecisionRuleVerb`.
- The run-calls spec, which `lym loom call-rules` prints, states the rule for whoever records rulings.

## Merge danger

**Door:** two-way
**Blast radius:** rulings
