```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set (stencil refusals, `postTriageHandOn`, `startTriageAgent`, digest help, `loop.go` field, test, summary) for sibling or twin drift.

no findings

Checks that came out clean:
- **F1, twin text:** the stencil's step 1 says to leave out a parked note, and it still reads true. The "two refusals above" in the escalation bullet now matches the two bullets, with the extra sentence escalating a parked or `depends_on` refusal.
- **F1, guard text:** `internal/boardengine/triageguard.go:194` still words its way forward as `waits` for a parked refusal. The review kept it on purpose, and the stencil's "whatever way forward it names" covers it.
- **F4, twin help text:** a search for the digest's caller list found only `internal/reportcli/digest.go`, and both the long help and the flag usage string were updated.
- **F2, event placement:** the triage event now records at post time, once. This fits the `postTriageHandOn` doc comment and the test's "one triage event" expectations.
- **F6:** `lym loom validate-description` returned ok after the blast-radius edit.

Tool calls:
1. `grep` for `is parked|parked or|outsider_text` and `two refusals` across `contracts`, `docs` and `internal`: my context did not hold the stencil's sibling texts or the guard's way-forward wording.

No throwaway repositories created.
