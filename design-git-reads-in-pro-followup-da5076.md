# Cut fixture-setup and transport git in the fabricengine test rig

`git-reads-in-pro-followup-da5076` · Note · enhancement, fabric, git

The task that moved the fabric engine's production git reads in process brought internal/fabricengine's tier1 git calls from 8,418 to 5,404. That misses the halving bar of 4,209.
Its census in the landing summary shows that most of the remaining processes do not come from production reads.
About 2,163 are children of another git (transport and hooks), about 1,725 are fixture setup and about 1,164 are writes and transport kept as git. Only about 748 are reads.
The halving cannot be reached by moving reads alone. It needs the test rig's fixture-setup git cut, for example by building fixtures once and copying them, or by writing them in process.
It also needs the transport children reduced. That work lies outside the finished task's Change, so the ruling left it to a later task.

The arbiter of run git-reads-in-process left this work outside the run when it ruled finding F1 of round 2 at Code-Bouncer: Accept 5,404 tier1 git calls for internal/fabricengine (a fall of about 36% from 8,418) as the outcome, applying the parent's ruling parent-4c461b; the run moves no more reads to chase the 4,209 bar, and the fixer has no work for F1.
