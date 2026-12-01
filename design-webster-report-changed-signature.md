# webster: implementer report cannot express a changed signature

`webster-report-changed-signature` · Note · enhancement, webster

Imported from [issue #340](https://github.com/Knatte18/loomyard/issues/340).

**What happened:** a plan card declared a function's return types in a form that left its caller unable to reach a value it needed.
The implementer returned a different type instead, and the implementer report's `renames` field cannot express that deviation.

**Why it is abnormal:** a necessary departure from a card's declared signature has no structured place in the report, so later stages may go on trusting the card's declaration.

**What to do:** give the report a field for changed signatures (or a general deviation entry) that later batches and review read.

Provenance: task `fabric-core-add-clone`, notes `11-clone-flow.md`.
