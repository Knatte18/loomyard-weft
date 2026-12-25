# Gate report does not list the files a cold fixer changed

`cold-fixer-edits-unreported` · Note · bug, gate

Imported from [issue #539](https://github.com/Knatte18/loomyard/issues/539).

**What happened.** A card gate was refused by the farm (the peer ran another lym build than the hub), and the gate's cold fixer was started on that refusal although no code had failed. It edited files anyway.

> The card gate refused to run: the call's host was the farm, and the farm on [peer] runs another lym build than this hub, with no verified release here.
> Its cold fixer started on that refusal although no code had failed, and on an earlier attempt of the same call it reworded comments.

In a second run:

> The first card 8 gate spent over ten minutes in its `fixing` phase.
> The cold fixer replied that the cause was a farm refusal (lym build mismatch with [peer]), not a code failure, and that it changed nothing.

Yet a test file of the card differed from what the card's agent had written: its header was re-wrapped and a test helper had gained a field. The agent kept both changes.

**Why it is abnormal.** An infrastructure refusal starts a fixer, which costs minutes, and the fixer edits the worktree under the agent that owns it, while its reply says it changed nothing.

**What to do.** Start no cold fixer on a farm refusal or any other failure in which no test, vet or lint ran. Report the files a cold fixer changed from the tree itself, not from its reply.

Provenance: test-cut-landing-fabric/weaver-06-landingcore-prreview-choices-a1.md, test-cut-landing-fabric/weaver-08-landingshed-rig-flow-a1.md
