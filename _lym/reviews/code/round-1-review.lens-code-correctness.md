```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function, branch and error path that the diff adds or changes through a concrete case.

**Cases run:**
- **`ReserveAccount`, new read before the ledger hold** (`accountreserve.go:53-57`)
  - Missing account file in a task worktree: it reads as the zero `accountFile`, `orchReserveAccounts` gives an empty map, and the judgment is unchanged. Correct.
  - Prime or beam worktree: it gets `nil` orchs, and `holdOrchReserve` reads a nil map as no orch accounts. That matches the old in-callback read. Correct.
  - Read failure, e.g. EACCES: the call returns `claudeengine: read the Claude account file: …` before any ledger write, and the ledger is untouched. The old path added the prefix `claudeengine: reserve an account for worktree "t": `, which the error no longer carries. The new text is the same as the sibling `toldCandidates` (`accountrow.go:309`). Correct.
  - `hub` empty is refused at line 36 before the read. Correct.
- **`ReserveLaunchRoom`, new read** (`launchroom.go:93-97`)
  - A non-auto setting or non-task worktree returns before the read, so no extra read happens. Correct.
  - Auto with `expected == 0` and a pending reservation: the read runs, but its result goes unused because the `holdsPending` branch returns first. That costs one harmless shared-lock read. Correct.
  - Read failure: it returns before the ledger is taken, so no launch wait is written. Before the change, an error inside the callback also left the ledger as it was. Correct.
- **`admitAndReserve(…, orchs, …)`** (`accountreserve.go:88-128`)
  - With `orchs` nil or `{1:true}`, `holdOrchReserve(order, orchs, 0, …)` gets the same value that `c.orchReserveAccounts(file)` gave before. The only difference is that the file is read earlier.
  - No call in its body reaches the account file. `judgeAccountsOver` → `pacing` / `accountUsage` touches config, the usage records (`takeHubReading` holds the usage-record lock) and the sample logs. `noLogin` only formats text. Correct.
- **Order of reads:** `toldCandidates` reads the account file, then `refreshStaleReadings` runs (network), then the new read. The orch rows are as fresh as before. Under the old code the account file's read lock was released straight after the read, so the judgment was never atomic with the file either way. The only added staleness is the time spent waiting for the ledger lock. Correct, with no change in behaviour.
- **Test helper `holdAccountFileWhileLedgerHeld`** (`accountreserve_test.go:88-124`)
  - With the fix, the first `now()` under the ledger hold is `pickorder.go:375` for `ReserveAccount` and `launchroom.go:101` for `ReserveLaunchRoom`. The holder takes the account file's write lock and waits for the ledger. The verb then finishes without touching the account file and releases the ledger. The holder gets the ledger and `tookLedger` is `true`. Pass.
  - With the fix reverted, `readAccountFile` inside `admitAndReserve` blocks on the holder's write lock. The holder's bounded wait runs out after 5 s and it releases the account lock. The verb then completes and `tookLedger` is `false`, so `t.Errorf` fires. The test fails on the inverted order for both rows. Correct.
  - Concurrent `now()` calls from `refreshStaleReadings`' goroutines run outside the ledger hold, so the probe finds the ledger free. `sync.Once` and `atomic.Bool` make the hook safe to call concurrently. Correct.
  - If the account lock fails inside `once`: `t.Errorf` runs, `started` stays false, and `t.Fatalf` follows. The goroutine never starts, so nothing blocks on the channel. Correct.
  - If the verb errors (`t.Fatalf`), the goroutine still sends on a buffered channel and releases both locks within 5 s, so nothing leaks past the hold. Correct.
  - flock locks belong to the open file description, so the probe's `TryRLock` conflicts with this same process's own ledger write lock and the probe sees it as held. Correct.

**Findings:**
- **NIT, class `design`**, `internal/shuttleengine/claudeengine/accountreserve_test.go:74,114`. The pass verdict depends on a fixed wall-clock bound: `accountFileHoldWait` is 5 s. With the fix in place, the test fails if the verb holds the ledger for more than 5 s after its first clock read under the hold. The work left at that point is sample-log reads, minting an id and writing the ledger, so this is unlikely. Evidence: `accountreserve_test.go:114`, and `pickorder.go:375-384` with `accountreserve.go:116-127` for the work done under the hold after that read.

No other correctness defect turned up in the changed code.

Tool calls: none. Every definition and path these cases needed was already in my context from the reading manifest.
