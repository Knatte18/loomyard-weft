# A hub can make each deploy wait for the operator to approve its diff

`deploy-needs-operator-approval` · Note · enhancement, landing, batten

## Seen

A hub that builds a tool it then runs, such as lym's own hub or tenter's, deploys each landing through `landing.deploy`
(`internal/battencli/land.go`, batten's `Land` row).
Code an LLM wrote becomes the next installed binary with no step between the landing and the deploy,
so review is the only boundary.
For tenter it matters most: a deployed tenter is what confines every other session.

## Idea

- A hub-level setting makes `landing.deploy` wait for the operator's approval.
  It is off by default; lym's own hub and tenter's hub turn it on.
- With it on, `Land` does every step but the deploy, and records the landed commit as awaiting deploy.
  The rest of the landing goes on: board prune, the ready notice and the worktree teardown.
- Awaiting deploys pile up rather than block: the operator sees the diff from the last deployed commit to the newest landed one,
  and approves it with one lym verb, which runs the deploy for that commit.
- The wait is a knock-off: no autonomy level settles it, and the orch never approves it.
- `update-plugins.sh` and any other deploy route go through the same approval while the setting is on.

## Open points

- How the operator reads the diff: a lym verb printing the range, or the commit list with the files each changes.
- Whether a hub's own config can turn the setting off, or only a layer no run writes.
