```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked that every step and check the fix introduced can be carried out from the state it names.

**MEDIUM.** The D3 check that `latest.measured` equals the call's start time cannot pass as written. The same check appears in D3's tier0 sentence and in the fifth acceptance criterion: "that row's `latest.measured` equals the call's start time" and "with the row's `latest.measured` equal to that call's start time".

The two values come from different places and are written at different precision:
- **`latest.measured`:** this is `record.Start`, the start of the costed tier record (internal/gatecli/report.go:330-331). It is a `time.Time` serialised at full precision (report.go:504, `json:"measured"`).
- **The call's start time:** the report's call row gives `"start": call.start.Format(time.RFC3339)`, which is whole seconds (report.go:399). `call.start` is the earliest `record.Start` among all of that call's records (report.go:342-346).

So the two strings never match exactly. They also differ in instant whenever any other record of the call starts before the costed tier record. The criterion as written can never be met, so the check leads nowhere.

Suggested rewording: require `latest.measured` to fall at or after the call's reported start, within the same second as one of the call's tier records. Or match `latest.measured` against the call's start at second precision. Either way, name the comparison the reader actually makes.

No other findings. The `--no-carry` flag exists (`lym gate test --help`), and the ratchet's `changesCost` (emptytier.go) does not count it as a cost flag. The new `package websterengine` tier1 rule in D4 is reachable. D6's fallback to standing fakes rests on D7's existing sentence.

Tool calls:
1. Read report.go:507-520 and grepped for how start times are recorded and printed. My context lacked the `package_costs` row shape and the call-start source.
2. Read report.go:370-405 and the lines where `call.start` is set. My context lacked how the report derives and formats a call's start.

I created no throwaway repositories.
