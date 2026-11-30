# Card 10 — gate-records-host

**Create:**
- `plan:internal/gateslot#RunRecord.HostOr` -> `func (r RunRecord) HostOr(caller string) string`

**Edit:**
- `internal/gateslot#RunRecord`
- `internal/gateslot#Wait`
- `internal/gateslot#TestWriteRunRecord`
- `internal/gatecli#reportGroup`
- `internal/gatecli#runReport` -> `func runReport(out io.Writer, records []gateslot.RunRecord, slug string, since time.Time, caller string) int`
- `internal/gatecli#runReportVerb`
- `internal/gatecli#reportCmd`
- `internal/gatecli#TestGateReport`
- `internal/gatecli/doc.go`

**Extends:**
- `internal/gateslot/doc.go`

**Intent:**
D18: the record names the host a tier ran on, and `lym gate report` splits by host.

`RunRecord` gains `Host` (`host`, omitted when empty), the machine name the tier ran on, and `TransferSec` (`transfer_seconds`, omitted when zero), the seconds the farm attempt spent sending the tree.
Its `Outcome` doc gains `no-verdict`, the outcome of a farm attempt that ended with no result or with the low-free-space flag (D17).
`HostOr` returns `Host`, or `caller` for a record without it, so a record written before the field, or by a local run, reads as the caller's machine.
`Wait` gains `Host` (`host`, omitted when empty), the farm's machine a call queued on the farm waits for (D14).
Both records stay tolerant: no reader refuses an unknown key (`PATTERN-tolerant-records`).

`runReport` takes the caller's machine name, which `runReportVerb` reads through `machinename.Name()`, and groups by slug, gate key and `HostOr(caller)`; rows gain `host` and sort by slug, key, then host.
A no-verdict record counts in a new `no_verdict_runs` and adds nothing to `tier_runs` or `wall_seconds`, so a farm attempt that judged no code never inflates a host's figures.
`reportCmd`'s Long says the split and the new count, and the Report section of `internal/gatecli/doc.go` is rewritten to the host split and `no_verdict_runs`.

`longWait` and `ranEveryListedTier` keep today's reading: a call whose tier ran on the farm counts with its no-verdict attempt and its local rerun, and its wall time spans both, which is the wait the call's front sees.
Bound: farm and local calls mix in that estimate, and `chooseCap`'s existing bound holds, a mis-picked cap costs cache money only, never a verdict.

`TestWriteRunRecord` gains a row: a record with `Host` and `TransferSec` reads back with both, a record with neither has no `host` key in its file and `HostOr("neve")` gives `neve`.
`TestGateReport` passes a caller name and gains rows: two records of one slug and key, one without `Host` and one on `septim`, give two rows, the first with the caller as host; a no-verdict record counts in `no_verdict_runs` alone.
They add about 0.05 s to one tier0 run.

**ImpactSummary:** two record fields and one `Wait` field, additive and tolerant; `runReport` gains a parameter that its one production caller and its one test pass, and every report row gains `host`.
