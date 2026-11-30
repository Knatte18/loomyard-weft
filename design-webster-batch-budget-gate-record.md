# Webster batches: estimates that match peak context, and a record of a batch gate red on an unrelated failure

`webster-batch-budget-gate-record` · Task · bug, enhancement, weaver, webster, report · running · Code-Burler-Review

# Part 1: batch estimates under the budget, peaks above it

## Seen

`docs/research/weaver-tuning-bench.md` (`83db39c3c`): three of the bench run's four batches peaked above the profile's 200k context budget,
although every batch's estimate was under it.

## Idea

Find what the batch estimate leaves out, such as the master's carried context, the files the implementer reads or the gate output it takes in,
and calibrate the estimate against the bench's measured peaks.

# Part 2: a batch gate red on an unrelated failure leaves no record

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
