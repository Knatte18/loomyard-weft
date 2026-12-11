```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added or rewrote in cards 3, 7 and 8 against the code at HEAD.

No findings.

Claims I checked, all of which hold:
- **Card 7, webster answer keys:** `runBrokeredWebster` records exactly `outcome`, `stuck_reason`, `batches_done` and `summary_title` (`internal/loomcli/brokerrun.go:137-142`).
- **Card 7, in-process envelope:** `c.runAndSync` is called at `internal/webstercli/run.go:151`. The envelope at lines 157-164 carries `fabricCommitted` and `warnings` as well, so the tented envelope does leave them out.
- **Card 8, `startSuccessFields`:** it returns `map[string]any` (`internal/loomcli/start.go:566`), so `startCmd` can add the two keys.
- **Card 8, live driver:** the host runner answers a live driver as done with `{joined: true, driver_guid}` (`internal/loomcli/brokerrun.go:256-259`).
- **Card 8, `ArbiterEnvelope` tags:** they are at `internal/loomengine/arbiter.go:288-300`, and the arbiter verb's `ok` envelope is the type the host runner records. The arbiter path itself is not re-read here.
- **Card 3, gate verdict strings:** `pass` and `fail` are the values the runner records (`internal/loomcli/brokerrun.go:156,158,165-166`), and an empty `GateVerdict` means no gate (`internal/strandbroker/rundir.go:50-51`).
- **Card 3, other sites:** `Handler.brokeredRuns` exists at `internal/strandbroker/handlerfacts.go:155`, and the `Run` accessors `StrandGUID`, `StrandName` and `RunDir` exist in `internal/shuttleengine/run.go`. `EndedNoResult` is at `internal/strandbroker/facts.go:104`.

Tool calls (one Bash call, five reads in it):
- `internal/loomcli/brokerrun.go:130-145`, because my context did not show the webster answer keys.
- `internal/webstercli/run.go:148-166`, because my context did not show the in-process envelope.
- `internal/loomcli/start.go:560-570`, because my context did not show the `startSuccessFields` signature.
- A grep of `internal/strandbroker` for `brokeredRuns`, to confirm the method exists.
- A grep of `internal/strandbroker` and `internal/loomcli/brokerrun.go` for the gate-verdict string values.

I created no throwaway repositories.
