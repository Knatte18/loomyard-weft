```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function or branch the diff adds or changes, I took one concrete case and ran it through the code.

**List: function or branch, the case I ran, verdict**
- `ReadListing` (absent file): `state.ReadJSON` returns zero, false, nil and the reader falls back to reading the run files. Correct.
- `ReadListing` (file that does not decode): `ErrDecode` is logged at Debug and reads as not found, so the reader falls back to the run files. Correct.
- `ReadListing` (read or lock failure): the error is returned and `Read` fails with "read the dobby's listing record". It is reported, not swallowed. Correct.
- `recordListing` with an empty `ListingPath`: returns at once. Correct.
- `recordListing` on its first write (`listingWritten` false): writes the record, then sets `writtenListing` to a clone and `listingWritten` to true. Correct.
- `recordListing` with an equal listing: the `DeepEqual` match skips the write. Times from `os.Stat` and from JSON decode keep the same location pointer across reads, so an unchanged listing does not force a write every tick. Correct.
- `recordListing` with a failed write: logs `Fail` once per episode and sets `listingWritten` to false, so the next tick writes again even if the runs are unchanged. Correct.
- `recordListing` with a nil `runs` (`listRuns` returned no runs): `Listing{Runs: nil}` marshals as `"runs": null` and reads back as nil, which yields no view runs. Correct.
- `drivePasses` when `listRuns` errors: returns before `recordListing`, so the record keeps the previous listing while the dobby stays live. This matches the "readers draw an older listing" log text. Correct as documented.
- `drivePasses` placement: the listing is recorded before `oweHandOverCatchUp`, the done-run filter and the spawns. None of these change a `RunView` field that `BuildView` reads, and the reader probes the one field that changes (the driver lock) again. Correct.
- `daemon` restart, or a scheduling hold at start (adopt hold, standing anchor move, owed catch-up): nothing removes or invalidates `listing.json`. A grep for `ListingPath` finds only the writer and the reader. `Live` reads true as soon as the new process holds the lock, so the reader draws the listing an earlier dobby process wrote until this process's first scheduled tick. That can last for the whole hold. **Not correct** (F1).
- An older lym binary running the dobby (no listing writer) after a newer one left `listing.json`: `Live` is true and the record is found, so the reader draws the frozen listing for as long as that dobby runs. **Not correct** (same as F1).
- `DobbyViewReader.runs` (alive and found): probes each driver lock again; a lock-probe error returns an error naming the slug. Correct.
- `DobbyViewReader.runs` (not alive): `readDobbyRuns` with nil acts. Correct.
- `dobbyRunViews` with nil acts: skips `restartPusher` and `settleCodeTip`, so every run whose records read is kept. `HubSlots`, the other read of the poll, calls neither. Correct.
- `dobbyRunViews` with acts (dobby wiring, owner archive): behaves as before, with `hubCodeTipDeps(prime)` built once per call, as before. Correct.
- `BuildView` owes mapping: `ReasonPushOwed` sets `PushOwed` and its error, `ReasonCodeTip` sets the tip and machine, and any other reason sets neither. Its precedence matches `runfsm.Act`. Correct.
- Code-tip owes after a settle in the same tick: the dobby records the `RunView` whose verdict was judged before `settleCodeTip` fetches or fast-forwards. After a fetch that brings the tip onto origin, the record still says the code tip is owed. A non-probe tick does not re-read an unchanged run, so it stays that way until the next probe tick or a status change. The removed path re-judged after the settle. **Lags** (F2).
- `runOwes` when `PushOwed` has no error: returns `overviewPushOwed` alone. Correct.
- `runOwes` with a short tip: no truncation and the "owed by" suffix is appended. Correct.
- `runOwes` with neither owed: returns "". Correct.
- `DobbyRunCells.Of` with an unreadable cell: `Owes` stays "", as before. Correct.

**Findings**

F1. MEDIUM, design, `internal/dobbyengine/listing.go:59` (`Listing` / `recordListing`) and `internal/battencli/dobbyreads.go:862` (`DobbyViewReader.runs`).
Nothing ties the listing record to the dobby process that is live now, so a live dobby's view can show runs and verdicts another process wrote.
This happens after a dobby restart until its first scheduled tick (indefinitely under an adopt hold, an anchor move or an owed catch-up), and for as long as a live dobby runs a binary that does not write the record.
The comments say the record is what "the live dobby's next listing rewrites" and that "a live dobby's runs are those its listing record holds", which promises the current process's listing.
Evidence:
- `internal/dobbyengine/loop.go:798-803`: scheduling, and with it `drivePasses` and `recordListing`, is skipped while held.
- `internal/dobbyengine/start.go:273-285`: `Live` checks only the lock.
- A grep for `ListingPath` shows no remover and no process stamp.

Fix: stamp the record with the writer's PID and start ticks and have the reader compare them with the state record, or remove the record when the dobby takes its lock.

F2. LOW, design, `internal/dobbyengine/passes.go:244` (`recordListing` call) together with `internal/battencli/dobbyreads.go:460` (`settleCodeTip` after the verdict).
The recorded verdict for a code-tip wait predates the settle that the same listing performs.
The Owes cell can show "code tip … missing on origin" for a tip the dobby has just fetched, until the run is re-read, which can be the next probe tick.
The removed overview path judged after the settle.
Evidence: `dobbyreads.go:375` (Judge) runs before `dobbyreads.go:460` (`settleCodeTip`), and `listRuns` in `passes.go:322-323` keeps unchanged views.

Tool calls:
1. Grepped `ListingPath`/`listing.json` across the code and read `listRuns`, to see whether anything removes or stamps the record and how the kept views are reused. My context did not have `listRuns` or the full set of record writers.
2. Read `HubSlots`, to confirm the other read of a poll starts no pusher and settles no code tip. My context did not have its body.
