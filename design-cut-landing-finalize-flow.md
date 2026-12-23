# landingshed: real-gate steps in TestFinalize_OverRealHub, and the Finalize tests they replace

`cut-landing-finalize-flow` · Task · enhancement, landing · draft

Decision record: [Sketch](decision-cut-landing-finalize-flow.md)

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md), [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md), [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Part L1 of D11. Of D3 it builds the five steps of the broad test, the rows steps 1 to 3 replace, and every Finalize, pre-merge and commit-status test no later part names. The shared fixtures move to a helper file. A stand-in row this part empties in docs/research/no-fake-other-modules/loom-landing.md is updated here. The wait D11 gives for tent-out-5-rest is met. The hub orch holds the task as a draft until the verdict of test-cut-fault-study is read, and changes the part first if D2 changes.
Delivers: One flow that lands over a real hub with a real gate, and a helper file the later landingshed parts use.
Exports: No production symbol is added.

The part changes these packages:

- internal/landingshed (about 300 changed lines)
