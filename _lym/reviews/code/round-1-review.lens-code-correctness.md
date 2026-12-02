```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete input through it.

**Function and branch list**

- `accountUsage`, empty machine record, no mark, hubs hold no reading: `takeHubReading` writes an empty-window record marked taken, and later reads skip the take. Correct.
- `accountUsage`, machine record holds a block only, no windows: the take runs and keeps `BlockedUntil` through `mergeUsage`. Correct.
- `accountUsage`, per-hub block later than the machine block: the returned map carries the later block, and the machine record is not changed. Correct.
- `accountUsage`, the hub record fails to read: the error propagates and the pick refuses. See finding 3.
- `takeHubReading`, a racing status line writes a reading before the lock is taken: the guard re-checked under the lock skips the take. Correct.
- `newestHubReading`, two hubs with equal read times, or a record whose windows have ReadAt 0: the earlier directory wins, and 0 beats -1. Correct.
- `knownHubAccountDirs`, own AccountDir already listed: deduplicated, since both paths come from `fabriclayout.ClaudeAccountsDir`. Correct.
- `recordedHubAccountDirs`, no hubs directory in a fresh state dir: an absent file reads as no entries. Correct.
- `mergeUsage`, a stored record with HubReadingTaken set: the mark is kept, and Windows is a fresh map. Correct.
- `RecordStatusLine` on `default` with an undecodable payload: returns `default` with no error and writes nothing. Correct.
- `RecordStatusLine` on an unregistered number: refuses and writes nothing. Correct.
- `RecordStatusLine` with a launch and no readable window: stamps the ledger and appends no sample. Correct.
- `RecordStatusLine` with a launch and a reading: the windows are re-read outside the ledger lock. See finding 1.
- `RecordStatusLine` with no launch: merges the reading alone. Correct.
- `recordLaunch`, held entry with a later LastActivity: the later time is kept. Correct.
- `recordLaunch`, another launch whose LastActivity is zero: pruned at once. See finding 2.
- `appendSample`, same windows at +59s: skipped. Same windows at +60s: appended. Changed windows: appended. Correct.
- `appendSample`, a sample older than the log's last one: appended out of order. See finding 1.
- `activeLaunches`, entry exactly 10 minutes old: counted as active; zero-time entries are excluded. Correct.
- `launchActivity`, stamp passed but not yet written: zero, with no transcript fallback, as D7 states. Correct.
- `launchActivity`, no stamp, transcript plus a newer subagent transcript: the newest time wins. A missing subagents directory gives the transcript's time. Correct.
- `statusLineTranscript`, a payload with no field or one that does not decode: empty. Correct.
- `statusLineCommand`, empty activity: the `--activity` flag is left out. Correct.
- `sessionKind` and `modelKey` on empty inputs: `session` and `default`. Correct.
- `operatorModel`, `--model=x`, `--model x`, and a trailing `--model` with no value: x, x, `default`. Correct.
- `operatorStatusLineArgs`, lym binary does not resolve: nil, nil, the gap is logged, and the session starts without the status line. `newSessionID` failure: returns an error. Correct.
- `OperatorLaunch`, operator args that carry their own `--settings`: two `--settings` reach claude. See finding 4.
- `SwitchAccount`, engine with no AccountDir: the block is recorded machine-wide, then it returns false, nil. `machineDir` failure: returns the error before any write. Correct.
- `currentHubPath`, outside every hub: empty. Correct.

**Findings**

1. LOW, design, `internal/shuttleengine/claudeengine/accountverbs.go:RecordStatusLine` and `sessionledger.go:recordLaunch`.
   - The sample takes `now` and the record's windows before the ledger lock is held.
   - Take two concurrent calls on one account: call A reads 10% at t1, and call B merges 12% and appends at t2 > t1 first. A then appends a sample at t1 holding 10%.
   - The log is no longer oldest first, which breaks `sampleLog.Samples`'s contract. It also shows the percentage falling, and the forecast would read that as a negative use rate.
   - The spacing check `sample.At.Sub(last.At) < sampleSpacing` goes negative in this case.
   - Evidence: accountverbs.go diff lines 496 (`now := c.now()`) and 545 (the read before `recordLaunch`); sessionledger.go diff lines 456 and 483–494.
2. LOW, design, `internal/shuttleengine/claudeengine/sessionledger.go:recordLaunch`.
   - An entry whose LastActivity is zero is pruned by any other launch's call, because `now.Sub(time.Time{})` exceeds `ledgerPruneAge`. One example is a run whose activity stamp has no write yet, since no tool call has run.
   - D7 prunes only entries older than 24 hours. A launch that has not been active yet keeps dropping out of the ledger and coming back.
   - Evidence: sessionledger.go diff lines 449–451; `launchActivity` returns zero for a missing stamp at diff lines 503–504.
3. LOW, design, `internal/shuttleengine/claudeengine/machineusage.go:accountUsage` / `recordedHubAccountDirs`.
   - Every account read now depends on the machine's hub record and on `/proc`. That covers every pick, ShowAccounts, AccountOverview, and SwitchAccount after its block is written.
   - `hubregistry.Open` refuses when `proc.Self()` fails. `machineEntries` refuses a record that does not decode, through `refuseUnreadable`.
   - So a corrupt hub record now fails every Claude launch's account pick. Before this change the pick read only cache files, which tolerate a bad decode. The hub record is consulted only for a one-time take and a fallback block.
   - Evidence: machineusage.go diff lines 78–81 and 178–185; hubregistry.go `Open` lines 92–101; `machineEntries` (the `refuseUnreadable` return).
4. NIT, design, `internal/shuttleengine/claudeengine/accountregistry.go:OperatorLaunch`.
   - lym's `--settings` JSON is put ahead of the operator's own args. An operator arg that carries its own `--settings` produces two flags.
   - Which one Claude Code keeps is not checked, so the status line may be lost silently.
   - Evidence: accountregistry.go diff line 194; statusline.go diff line 112.

**Tool calls**

1. Bash: I grepped `accountmigrate.go` for usage paths, read `hubregistry.machineEntries`, `fabricengine.ReadShortname` and `claudecli.machineKeeper`. My context lacked the failure paths of the hub record read, which the new account read depends on, and the dirs the machine keeper hands `RecordStatusLine`.

I created no throwaway repositories.
