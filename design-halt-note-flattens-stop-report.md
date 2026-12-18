# loom-halt note flattens an agent's multi-line stop report into one line

`halt-note-flattens-stop-report` · Note · bug, friction

Imported from [issue #503](https://github.com/Knatte18/loomyard/issues/503).

## What happened

A run halted `blocked` at Darn-Write with anomaly `escalation-to-human`.
The agent had stopped on a limit its task set and handed back a long multi-section markdown stop report.
The `loom-halt.md` note quotes that report as one single line inside the fenced reason block:
newlines are gone, so headings, tables and lists run together.

Excerpt of the reason block:

```
# Stop report: the hydraulic graph moves bit annulus pressure by 609 Pa The case runs stopped at a pressure difference over 100 Pa, the limit set for them. ... ## Stop condition The limit: stop and report when a difference in a pressure exceeds 100 Pa, ... - **Pressure limit holds for the hydraulic graph change.** ... ## Method ```yaml runs: frosk-timing ...
```

The embedded yaml fence also sits inside the note's own fence, so the note's fence structure is unreliable.

## Why it is abnormal

The report is the only record of the stop's evidence, and the flattened form is hard to read for the operator and for any later reader of the note.
The reason of other halts (a gate failure, a decision halt) is already a single line, so the flattening seems built for those.

## What to do

When a halt reason comes from an agent's own report, write it to the note with its line breaks kept.
Use a fence longer than any fence inside the report, or put the report in a separate file the note links to.

verify-copies-follow-graph/loom-halt.md
