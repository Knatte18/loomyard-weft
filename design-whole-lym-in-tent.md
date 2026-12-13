# Run the whole of lym inside the hub tent, not only its LLM sessions

`whole-lym-in-tent` · Note · feature, shuttle, dobby, batten, gate, git

## Decision (operator, 2026-12-13)

The whole of lym runs inside the tent, not only the LLM sessions it spawns.
lym started in a hub stays inside that hub: everything it runs, git, gate tiers, builds, Drift, hooks and deploys included,
runs inside the same confinement, so a plant an agent leaves in a worktree can do nothing outside it.
This replaces P7's design line that lym, built from reviewed and landed code, runs unconfined.

## What lym needs beyond the hub's folders

To be settled in Discussion, each as a grant named in the policy:

- the hub's prime, Bolt and task worktrees, and its `.lym/` state;
- tmux's socket and creel's daemon socket;
- `~/.claude` for the sessions and their login, read-only where the login allows;
- push and fetch to the hub's GitHub remote, and Slack, through the proxy;
- the farm's socket, and the gate slots.

## What it makes moot

Holding host git, tests and builds apart from agent-written files becomes unneeded wherever lym itself is confined:
`tenter freeze` around lym's git, most paths of `docs/research/llm-code-run-unconfined.md`,
and the broker that lets a tented session reach lym's verbs outside.
Discussion lists which open P7 tasks this drops or changes.

## What stays outside

The operator's own shell and editor on a worktree, and whatever pulls the pushed branch, stay unconfined.
