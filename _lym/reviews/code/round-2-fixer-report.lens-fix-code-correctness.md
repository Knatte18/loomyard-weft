```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of commit `769b10492` (F1).

No findings.

- `unattendedAcceptHold`: a decision escalation with open BLOCKING keys `f1, f2`, class decision included, now returns "holds open BLOCKING findings (f1, f2)", and the verb refuses before `record`. With no open keys, a green gate and every input read, it returns "" and the accept records. A facts read that errs behaves as before.
- `ReadEscalationFacts`: `openBlockingKeysOf(ledger, "")` still counts every class, and a ledger that fails to read leaves `OpenBlocking` nil and names the input in `Unreadable`.
- Callers: the earlier grep found no other reader of the removed field, the removed `slices` import had no other use shown in the file, and the gate on both packages passed at tier0.
- Tests: the fix adds none. The rewritten refusal row cannot express the old per-key filter, since the field is gone, but it fails if the decision cause skips the check. `TestReadEscalationFacts` still pins that the decision-class `beta` stays in `OpenBlocking`.
- Slower tiers: they were not run. The one integration assertion on an unattended accept that the grep surfaced (`circling_integration_test.go:163`) expects a refusal over an unread input, which this change does not touch.

Tool calls:
- One `git grep` for unattended cases in integration, smoke and `cmd` tests, because my context did not show those files.
