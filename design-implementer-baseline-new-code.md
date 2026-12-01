# implementer: test baseline taken from new code instead of the old-code run the card asked for

`implementer-baseline-new-code` · Note · bug, webster

Imported from [issue #343](https://github.com/Knatte18/loomyard/issues/343).

**What happened:** a card asked for literal expected lists in a test to be taken from a run against the old code.
The implementer took them from the new code's output, and checked only the order by reading the old functions.
It reported this deviation.

**Why it is abnormal:** expected values copied from the code under test cannot show that behaviour was preserved.

**What to do:** make the implementer stop or escalate when it will not run the capture a card asks for, or give plans a supported way to capture a baseline from the old code before the change.

Provenance: task `fabric-core-add-clone`, notes `webster-master.md`.
