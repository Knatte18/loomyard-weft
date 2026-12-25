# Farm build mismatch or listener drain fails the gate instead of falling back to another host

`farm-build-mismatch-fails-gate` · Note · bug, farm, gate

Imported from [issue #540](https://github.com/Knatte18/loomyard/issues/540).

**What happened.** Card gates whose host was the farm failed, with no test failure, because the peer's lym build differed from the hub's. In one run the farm listener also drained in the middle of a run.

> The card gate refused to run: the call's host was the farm, and the farm on [peer] runs another lym build than this hub, with no verified release here.
> `--host local` got the gate through.

> The first card gate ran on the farm, was not done for two calls, and then failed with no test failure:
> the farm listener drained mid-run for a binary replacement and the next run was refused for a build mismatch.
> Every gate after that ran with `--host local`.

A third note reports the same build mismatch refusal on another card.

**Why it is abnormal.** A peer replacing its binary or lagging a build fails the gate of a change that has nothing wrong. Each agent has to find `--host local` itself, and after that stops using the farm.

**What to do.** On a build mismatch or a listener drain, fall back to another eligible host, or the local one, within the same call, and say so in the report. Let a draining listener finish the runs it accepted.

Provenance: test-cut-landing-fabric/weaver-06-landingcore-prreview-choices-a1.md, test-cut-landing-fabric/weaver-08-landingshed-rig-flow-a1.md, test-cut-shed/weaver-24-loomshed-rig-a1.md
