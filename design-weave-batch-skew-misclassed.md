# A build skew inside a Weave batch is classed escalation-to-human, not build-skew

`weave-batch-skew-misclassed` · Note · bug, loom, webster, shed

Imported from [issue #485](https://github.com/Knatte18/loomyard/issues/485).

## What happened

A run halted `blocked` at Weave with anomaly `escalation-to-human`. The reason was a build skew:

> batch 14-live-farm-tests stopped: weaver: batch prompt edit directive: editdirective: stencilstore: stencil "engine/claude/edit-directive" was written by lym build 28a7f514a37af0e384524146f780501a5cc21e29, which is newer than the running build ce423aa8ff9a56197efb05e274f770c813661e58, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board

## Why it is abnormal

lym has a `build-skew` anomaly kind, and the driver hands such a run to a fresh driver when a newer build is on disk.
`loomengine.ClassifyHalt` gives that kind to a `failed` state only, so a skew met inside a Weave batch ends as a `blocked` escalation to a human.
The stop also carries two ways forward: the skew's own (restart the driver) and the generic "fix what the stop names, then re-step the Weave row".

## What to do

Carry the skew class through weaver's batch stop, so a stencil or config skew in a batch is classed `build-skew`.

Provenance: lymnet-farm-layer/loom-halt.md
