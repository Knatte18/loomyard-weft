```yaml
lens: fix-proposal
outcome: reported
```

Findings (lens fix-proposal):

1. **LOW** — `internal/hubview/header.go`, the `if gateErr != nil { farmErr = nil }` added in `serveHeader` (F3).
   - The reviewer's premise is that a non-nil `gateErr` already carries the farm read failure. That holds only when `gateErr` comes from the farm queue read.
   - `readHubGate` also joins `holdersErr`, `waitersErr` and `recordsErr` (`gateruns.go:180-185`), and any of them makes `gateErr` non-nil.
   - Case: a corrupt run record gives `recordsErr`. A `ReadState` failure on a listener that is not live is not read by `readFarmQueue` (it returns at `!live`, `gateruns.go:192`), so only `readFarmState` sees it.
   - The fix then drops that cause, and `GateCause` shows the record error alone. The farm shows `down` with no cause.
   - A proposal that holds in that case also drops the `farmErr` only when it duplicates `gateErr`, for example by testing whether `gateErr` contains it. This is a narrow case, and the cause is only partly lost.

2. No findings on F1, F2, F4 or F5. Checked:
   - F1: `farmBarState` returns `farmBarIdle` before it asks `DownReason`, the same order as `readFarmState`. `readListener` returns a zero record with no error when none is found, so a hub with no listener reads `idle`. A `liveListener` error is a read error and gives `down`, which matches `readFarmState`'s error path.
   - F2: the `tier0` expectation is verified. The fixer's break of `Tier` failed the test with `Tier:tier9`.
   - F4: the dropped row's message and its `farm switch` check both survive in `TestServer`. The fixer's break showed that the added check fails.
   - F5: the new refusal applies to `KindAsking` only, and the other kinds keep their message.

Calls:
- `grep` on `readHubGate` in `internal/hubview/gateruns.go`: my context held only the review's description of what it reports, not its body, and F3's proposal rests on that body.

No throwaway repositories created.
