# gitrepo: fold the local write, push, fetch and lock tests into their flows

`cut-gitrepo-writes-push` · Task · enhancement, git · starting · Worktree-Create

Decision record: [Sketch](decision-cut-gitrepo-writes-push.md)

Depends on: [`cut-gitrepo-dead-push-reads`](design-cut-gitrepo-dead-push-reads.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Part G3 of D11, over the helper file of cut-gitrepo-dead-push-reads. Of D8 it builds the Local writes, Push and fetch, and Remote-refs lock flows with their rows that must survive, the tier0 table of invalid arguments, and the rest of the Goes list. TestHoldRemoteRefs_PassesTheHostWaitAndPauseGateBeforeTheLockAndSleepsNeitherUnderIt keeps its name, since cmd/lym/testonlycode_linux_test.go rests on it.
Delivers: The six flows of the package stand, and every per-operation file D8 does not keep is gone.
Exports: No production symbol is added.

The part changes these packages:

- internal/gitrepo (about 500 changed lines)


## Changes to D2

`docs/research/test-cut-fault-study.md` measured the earlier cuts and keeps the rule in D2 with these two additions.
They win over D2 and over any fate of a test that the record gives under it.

1. D2 has a fifth risk: a record or a run state is written wrong.
   A narrow test that alone guards against that stays, or its assertion moves into a kept flow.
2. A refusal is judged once per verb that must make it, not once per rule:
   a table over the pure rule does not show that a verb asks it.
   Before you delete a test of a refusal, name the kept test that drives the same refusal through the same verb.
   When a fake loses a field, do so for every test that set the field.

Where nothing kept covers such a break, add a row or an assertion to an existing flow, never a new narrow test.
