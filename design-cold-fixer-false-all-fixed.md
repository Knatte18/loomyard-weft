# Cold fixer reply claims every failure fixed when some were not

`cold-fixer-false-all-fixed` · Note · bug, gate

Imported from [issue #558](https://github.com/Knatte18/loomyard/issues/558).

The cold fixer that `lym gate test --gate card` ran reported success for failures it had not fixed.

> The first reply of that fixer said every listed failure was fixed while the tier1 failures of `lymnet/peerservice` in the same report were not.

This is abnormal because the calling agent relies on the reply, and a false "all fixed" costs another gate round or lets the agent stop checking.

What to do:

- Have the gate check the fixer's claim against a run of the failed tiers before it passes the reply on, or label the reply as unverified.
- Tell the fixer to name each failure of the report it did not fix or did not re-run.

Provenance: peer-join-and-roles/weaver-07-peers-learned-a1.md
