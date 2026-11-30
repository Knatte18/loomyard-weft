# Batch recorded done leaves no record of a batch gate that exited 1 on an unrelated failure

`batch-report-unrelated-gate-fail` · Note · enhancement, webster, report

Imported from [issue #314](https://github.com/Knatte18/loomyard/issues/314).

## What happened

A webster batch fork ran its batch gate once, got exit 1 on a tier0 failure it judged unrelated to its cards, and did not rerun it.
The batch report read `status: OK` and the batch was recorded `done`.
The run summary says all execution batches recorded `done` and carries nothing about the red gate; the fact survived only in the Webster master's friction note.

## Why it is abnormal

The batch prompt allows `OK` when a batch gate step fails only on failures the cards did not cause, and leaves them to the `webster` gate.
The recorded outcome then cannot be told apart from a batch whose gate passed.
A misjudged or intermittent failure that the `webster` gate does not reproduce leaves no trace in the run's records.

## What to do

Have the batch report carry the batch gate's result, naming each failure judged unrelated, and show it in the batch digest and run summary.

Provenance: task slug `fabric-core-merge-landing`, note `webster-master.md`.
