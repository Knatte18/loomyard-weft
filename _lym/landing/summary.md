# Send a raddle approval question to the orch once

When a raddle agent's split waited for its parent's approval, the orch got the same request twice.
First came the waiting notice that `raddle-propose` posts.
Then the agent's own approval question reached it again later, after the run relay had offered it to the answerer.
The answerer may never settle a split's approval, so it always passed the question on.

This change makes the orch get one item per approval question:

- **The relay sends a raddle agent's question straight to the orch.**
  `relayengine` starts no answerer on a question whose sender has the new `agentname.RoleRaddle` role.
  A raddle agent asks its parent only to approve or change its split, or to amend the record it splits, and only the orch settles those.
  The loom raddle table now takes its role name from that constant.
- **In parent mode, `raddle-propose` posts no waiting notice.**
  The agent's ask, a post that expects the parent's reply, is now the one message that says a proposal waits.
  `raddle-approve` no longer refuses a parent-mode session for a missing notice.
  Interactive mode, where the operator approves in the pane, still posts the notice and still requires it.
- **Agent texts follow.**
  The raddle agent's parent-mode rules say its ask is the one message that tells the parent.
  The orch role now opens `role-raddle-split.md` on a question from `<shortname>:<slug>:raddle`, whether it comes direct or quoted in a `[relay] question` forward.
  The answerer's prompt drops its rule for raddle approvals, since it no longer receives them.
  `docs/overview.md` and the `relayengine` package doc describe the new route.

## Design decisions

- The relay picks out the question by its sender's role, which Go forms, rather than by the wording of the question.
  Every question a raddle agent asks goes to the orch, approval or not.
  The agent's rules leave it no other question for its parent.
- The notice stays in interactive mode.
  There the operator approves in the pane, and the notice is the only thing that tells the orch a split is ready.

## Merge danger

**Door:** two-way
**Blast radius:** relay
