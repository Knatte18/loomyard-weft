# Card gate output carries a stale fixer reply saying the gate did not run

`card-gate-stale-fixer-reply` · Note · bug, gate, webster

Imported from [issue #535](https://github.com/Knatte18/loomyard/issues/535).

**What happened.** From the note: "A later call's fixer reply said the card gate \"did not run\" (farm build mismatch), although the same output listed passing tier runs, so the reply described an earlier state."

**Why it is abnormal.** One card gate output contradicts itself, so the reader cannot tell from it whether the gate ran.

**What to do.** Attach a fixer reply only to the call and tree it was produced for, or mark it as coming from an earlier call.

Provenance: test-cut-cli-misc/weaver-30-beam-tick-flow-a1.md
