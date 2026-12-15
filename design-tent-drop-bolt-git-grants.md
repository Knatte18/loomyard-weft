# Tent: drop the Bolt git write grants once every records write goes through the broker

`tent-drop-bolt-git-grants` · Task · enhancement, fabric · starting · Worktree-Create

Depends on: [`tent-bolt-git-via-broker`](design-tent-bolt-git-via-broker.md)

## Seen

The agent policy grants a tent write access to the records store's git directories (bolt-git-objects, bolt-git-refs, bolt-git-logs) so tented `lym` verbs can commit and pull there.

## Idea

Once every records write goes through creel's broker, drop the three grants from the agent policy and from tenter's test data, and add the three directories to the tent check's write probes.