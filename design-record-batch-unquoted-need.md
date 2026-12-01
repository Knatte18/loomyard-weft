# record-batch refuses a NEEDS_PARENT report with an unquoted need and drops the question

`record-batch-unquoted-need` · Note · bug, webster

Imported from [issue #320](https://github.com/Knatte18/loomyard/issues/320).

`lym webster record-batch` refused a batch report as malformed YAML, and the NEEDS_PARENT question it carried never reached the parent.

What happened:
the batch agent's report wrote its `need` field as a bare YAML scalar containing `: `.
`record-batch` refused it with:

```
runplan: report _lym/webster/reports/01-rheology-at-state.yaml: yaml: line 3: mapping values are not allowed in this context; way forward: `lym webster recover-batch 1` archives the malformed report and re-drives the batch
```

The batch then needed a recovery run (spending one of the batch's recoveries) only to re-file the same need, quoted.

Why it is abnormal:
the report is written by an agent as free text, and a free-text `need` with a colon is likely.
The refusal discards a question meant for the parent, and the recovery is expensive for a quoting slip.

What to do:
either make the report parser tolerant of a bare scalar in `need`, or have the report-writing guidance and the refusal say to quote free-text fields.
Better still, have `record-batch` reject the report back to the same agent so it can fix the quoting without a full recovery.

Provenance: task `cuttings-cell-state-rheology`; notes `webster-refusal-record-batch.md`, `01-rheology-at-state-recovery.md`.
