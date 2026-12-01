# Landlock area: per-role rulesets nested in the hub domain

`area-per-role-rulesets` · Note · enhancement, shuttle, reed

Imported from [issue #355](https://github.com/Knatte18/loomyard/issues/355).

## Seen

The Landlock area in `docs/research/platform/landlock-area-2026-11-23.md` is one domain per hub: the hub root is granted with every right, so every agent of the hub can write every worktree, `_bolt` and `.lym` state.
A reviewer, a read-only probe and an implementer therefore have the same reach.

Landlock nests: a ruleset applied inside a domain can only narrow it, and the research measured that a nested ruleset cannot widen the first.
Its scopes (signals, abstract sockets) admit the same domain or one nested in it, so a role's narrower domain stays reachable from the hub domain's processes (orch, dobby).

## Idea

Add a second, per-role layer on top of the hub domain.

- The pane command of a strand becomes a launcher, `lym area exec --role <role> -- <agent argv>`, that applies a role ruleset nested in the hub domain, then execs the agent.
  The tmux server and the hub domain stay as the research has them.
- Role rulesets, as a start: a reviewer or read-only role gets the hub root read-only plus its scratch directory; an implementer gets write access to its own worktree and read access to the rest.
- Bound to state in the task: worktrees share the prime's `.git` (objects, refs, each worktree's git dir), so an implementer needs write access to it, and one implementer can still alter another worktree's branch through shared refs.
  A per-worktree write rule narrows the working files, not the git state.
  The note must say what the rule does and does not claim.
- Roles come from `agents.yaml`, so the rules can sit beside each role's other settings.
