```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I walked every function and branch the diff adds or changes with concrete inputs.

**Cases run**

| Function or branch | Case run | Result |
|---|---|---|
| `shedrun.AppendSessionSpan` | Absent file | Correct. One span written. |
| | 11 old spans of a key plus 10 new ones | Correct. The sort runs by end, newest first, and keeps 10 per key. |
| | A corrupt file (`{`) | Wrong. See F1. |
| `shedrun.ExpectedSessionTime` | Absent file, 2 spans, 3 spans, 4 spans (even median) | Correct. |
| | Spans of other keys | Correct. Ignored. |
| | Corrupt file | Correct. The error names the path. |
| `shedadapters.recordSessionSpan` | Outcome other than done; empty row; zero start; end not after start; no run record; run record read error | Correct. All return without a write, and the read error is logged at Warn. |
| | Append failure | Correct. Logged at Warn, non-fatal. |
| `shedadapters.LaunchEstimator` | Empty `RowName` | Correct. Returns 0. |
| | Empty current row; no run record; history read error; unknown key | Correct. All return 0, errors logged. |
| | Known key | Correct. Median returned. |
| | A spec whose `RowName` differs from the status row | Questionable. See F2. |
| `shuttleengine.waitForAccountRoom` | nil estimate | Correct. Every ask gets 0. |
| | Set estimate | Correct. Asked once, the same value on every ask. |
| | Resume, or an engine without the capability | Correct. Returns before the estimate. |
| `claudeengine.fitRefusal` | Pacing off | Correct. "". |
| | Lacking window | Correct. Skipped. |
| | 50 % used, 4 h to reset, burn 8, session 8, expected 4 h | Correct. 114 &gt; 95, so it refuses with the expected text. |
| | Window past its reset | Correct. Used 0, `resetsIn` is the full length, forecast `rate × min(expected, length)`. |
| | Zero-usage account with no rate | Correct. `rateOf` gives 0, forecast 0, admits. |
| | Seven-day window 85 + 4×4 = 101 &gt; 100 | Correct. Refuses. |
| | Near a window's reset | Correct. `min(expected, resetsIn)` goes to 0 and the forecast goes to `used`. A long, fast session is therefore admitted at the window's tail rather than waiting forever. That matches the declared "earlier of end and reset". |
| `claudeengine.fitOrder` | Mixed admitting, refusing and blocked candidates | Correct. Only admitting ones are re-judged, and the stable sort keeps newly refused ones ahead of old refusals and blocked ones last. |
| | No admitting candidates | Correct. A no-op. |
| `admitAndReserve` with `expected` 0 | — | Correct. Unchanged path. |
| `admitAndReserve` with `expected` &gt; 0 and every account fit-refused | — | Correct. Refusal returned, nothing reserved, the wait recorded by `ReserveLaunchRoom`. No path reserves or starts. |
| `ReserveLaunchRoom` with an open untaken reservation | — | Admitted without the fit check. That is a scope matter, not mine. |
| `hubgeom.UsageHistoryPath` | — | Correct. `HubPath` is always set by `lymcwd` (lymcwd.go:116, 266), so the path is always absolute under the Bolt `.lym`. |

**Findings**

- **F1. MEDIUM, design, `internal/shedrun/usagehistory.go:80` (`AppendSessionSpan`).** A history file that fails to decode never recovers.
  - `state.UpdateJSON` aborts on a decode error before `mutate` runs (state.go:157–180, "A decode failure on an existing file aborts before mutate runs, and no write happens").
  - So every later append fails, only a Warn is logged (sessionusage.go:48–50), and every estimate reads as unknown (sessionusage.go:75–79).
  - The feature is silently off for that hub until someone deletes the file by hand.
  - For a never-tracked cache that a fresh machine starts without, a corrupt history should be read as empty and rewritten, not kept forever.

- **F2. LOW, design, `internal/shedadapters/sessionusage.go:62–74` (`LaunchEstimator`).** The estimate keys on the run status's current row (`currentRunRow`), not on `spec.RowName`.
  - It checks `spec.RowName` only for non-emptiness.
  - When the spec being launched belongs to a different row than `status.CurrentProducer`, the estimate reads another row's spans. That happens when a `goto` has moved the status (shedengine/goto.go:152, 295) or when the status has advanced (persist.go:139) before the launch.
  - The spec already carries the row that spawns it. Keying on it at launch would remove that window.

- **F3. LOW, consistency, `internal/shuttleengine/claudeengine/pickorder.go:182` (`fitOrder`) against `AccountOrder`/`AdmitAccount` (accountadmit.go:55–66).** The fit check runs only inside `admitAndReserve`.
  - The candidate listing built by `AccountOrder` still shows an account as `Admitted: candidate.refusal == ""` by the horizon forecast alone.
  - While a launch waits on fit room, the overview can therefore list that same account as admitting.

No throwaway repositories created.

Tool calls:
1. Grepped `lymcwd` for `HubPath` and `shedengine`/`sheddriver` for where `CurrentProducer` is set. My context lacked whether `HubPath` can be empty (which would make the history path relative) and when the status row moves relative to launches.
