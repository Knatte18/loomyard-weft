# Send a raddle agent's question straight to the approver, once

A raddle agent that asked for approval of its proposal reached the approving session twice.
The `raddle-propose` verb posted a waiting notice, and the agent's own ask followed.
The relay then started an answerer on that ask, which handed it on, so a second item arrived.

## What changes

- The relay no longer starts an answerer on a question from a raddle agent.
  `offerAnswerer` in `internal/relayengine/answerer.go` returns false for such a sender, so the question is forwarded as a question item with verdict `orch`.
  A raddle agent's asks are the split's approval or change and an amendment of the decision record it splits, and only the approver settles those.
  The answerer's stencil drops its now-redundant hand-on rule for raddle approvals.
- In parent mode `raddle-propose` posts no waiting notice, since the agent's ask is that message.
  `raddle-approve` then no longer requires the notice outside operator mode.
  In interactive mode the notice to the operator is unchanged.
  The agent's mode rules say the ask is the one message that tells its approver a proposal waits.
- The role file `role-raddle-split.md` now covers both asks a raddle agent makes:
  approval of the split, and a change to the decision record, which the approver records with `lym loom decision add` or `lym loom decision replace`.
  Any other question from a raddle agent is answered as an agent's question from any run.
  The role index points at the file for such a question.
- `agentname.RoleRaddle` names the role, and `raddletable.go` uses it instead of a string literal.
- `docs/overview.md` and the relay's package doc describe the routing.

## Tests

- `TestRaddleProposeVerb` expects no notice in parent mode and one in interactive mode.
- `TestRaddleApproveVerb` gains a case where a parent-mode propose with no notice is approved.
- The relay's answerer test posts a raddle agent's question, checks that no answerer starts, and checks that the forward carries verdict `orch` and quotes the question.

## To check by hand

- The raddle agent's mode rules in `internal/loomengine/raddletable.go` and the role file's wording were not run against a live raddle session.

## Merge danger

**Door:** two-way
**Blast radius:** relay
