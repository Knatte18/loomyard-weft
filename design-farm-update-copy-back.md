# lym gate test -- -update passes on a farm host without writing the golden back

`farm-update-copy-back` · Note · bug, gate, farm

Imported from [issue #513](https://github.com/Knatte18/loomyard/issues/513).

## What happened

While fixing a code review round, an agent re-rendered a golden file with `lym gate test ... -- -update`.
The friction note says:

> `lym gate test ... -- -update` chose the farm host, passed, and left the local `settings-golden.json` unchanged.
> Nothing in its output says that files a test writes stay on the farm; `--host local` wrote the golden.

## Why it is abnormal

The run reports a pass although the write it was asked for never reached the worktree, and nothing says so.
An agent that trusts the pass keeps the stale golden.

## What to do

Make a run that passes `-update` (or otherwise writes files in the tree) either stay on the local host, copy the written files back, or refuse or warn on a farm host and name `--host local`.

Provenance: `peer-slots-verb/burler-code-r1.md`
