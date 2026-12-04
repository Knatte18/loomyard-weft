```yaml
lens: code-affected-set
outcome: reported
```

Covered the code-affected-set lens: for each change, I traced everything that calls, reads, asserts or documents it, then applied the repository's rules, the declared PATTERN changes, and the commit trailers.

**Per change, the set found and whether it is covered:**

1. **`State.Started` field, written in `farmlisten/run.go:81`.** Covered.
   - Readers are `awaitedDial` and the new test. `liveListener`, `farmStatus` and `farmStartDue` read the record but not this key.
   - The listener's later rewrites (`accept.go:260` `writeRecord`, called from `accept.go`, `drain.go` and `update.go`) all write `h.record`, which starts as the record holding `Started`, so the stamp survives every rewrite.
   - Older binaries ignore the key under PATTERN-tolerant-records, and `omitzero` keeps old records readable. `go.mod` is at go 1.26, so `omitzero` and `max` are available.
   - The docs are updated: the `farmlisten/doc.go` State record section and the `lymdirs/dirs.go:223,234` descriptions are still accurate.
2. **`FirstDialGrace` and `AwaitsFirstDial`.** Covered. Callers are `awaitedDial` and `farmExpectBound`. Docs: `farmlisten/doc.go` and `farmdoc.go:132` are updated.
3. **`farmwire.RedialBackoffCeiling`, and `farmserve.DefaultBackoff` now using it.** Covered.
   - The value is unchanged at 30s.
   - `PATTERN-daemon-wakeups.md:136-137` ("doubling to 30 seconds") is still true, and so are `farmserve/doc.go:105` and the `farmwire/heartbeat.go` file header (updated).
   - `PATTERN-gate-farm`'s route rule is not affected, since `farmlisten` already imports `farmwire`.
4. **Rename `errFarmRedialing`→`errFarmExpected` and `farmAfterRedial`→`awaitExpectedFarm`.** Covered. Every reference is renamed; a grep finds no stale name outside `farmchoice_test.go`'s `redialSignal` helper, which still describes the lost-farm case correctly.
5. **Wait bound raised from `RedialGrace` (30s) to `farmExpectBound` (60s), and the printed "waits up to" line.**
   - No test asserts the printed duration.
   - `PATTERN-daemon-wakeups.md:69-70` lists only the slot weighing in `farmchoice.go`, not this wait, which has its own deadline. No entry is needed.
   - `farmdoc.go` is updated. `farmdoc.go:56-58`, which describes when the SSH start runs, is still accurate.
6. **`listenerLeaser.asksForFarm` and the `leaser()` wiring.**
   - The production caller is `farmchoice.go:404`.
   - The other construction site, `farmroute_integration_linux_test.go:206` (`listenerLeaser{location: location}`), now gets `asksForFarm: false`. That test drives the lost-farm redial, which every call still waits for, so it is unaffected.
7. **`farmStartStamp` / `lastFarmStart` extracted from `startFarmInBackground`.** Covered. `TestFarmStartDue` is unchanged and still holds. `lymdirs.FarmStartStampName`'s doc ("touched when a gate call starts the farm's server over SSH") is still accurate.
8. **Commit trailers.**
   - The `Root-Cause:` trailer is present and names the defect in `listenerLeaser.Farm` that the diff changes.
   - No `Pattern-Departure:` trailer is present, and none is needed.
   - No `Loosened-Check:` trailer is needed: `TestAwaitExpectedFarm` only renames, and its assertions are unchanged.
9. **Declared PATTERN changes.** The directive declares none, so nothing is owed.

**Findings:**

- **BLOCKING, `design`, `internal/gatecli/farm_test.go:217-226`.**
  - **Summary:** The new test `TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial` rewrites the state record that `farmlisten` owns. It reads it, sets `record.Started`, and writes it back from `gatecli` with `state.WriteJSON(paths.State, paths.State+".lock", record)`, spelling the lock path by hand.
  - **Rule broken:** `pattern/PATTERN-test-stand-ins.md`, "A repository module has no stand-in": "A test never hand-writes another module's state, records…"; "A record of another module is written by that module's own writer… The test edits no byte of either"; "No change adds a stand-in this rule forbids."
  - **Not an excuse:** the same pattern already exists at `farm_test.go:164`, but the rule forbids adding another.
  - **Suggested fix:** give `listenerLeaser` (or `awaitedDial`) an injectable `now`, which the rule allows because a clock is not a stand-in. The rows then read at `Started + FirstDialGrace` instead of backdating the record.
  - **Evidence:** `farm_test.go:217-226` (diff piece 004); `pattern/PATTERN-test-stand-ins.md`, section "A repository module has no stand-in".

I created no throwaway repositories.

**Tool calls:**
1. A grep of `internal/`, `cmd/`, `docs/` and `pattern/` for prose about `RedialGrace`, redial and backoff. My context had no search of the docs and pattern files that describe the changed wait and backoff.
2. A grep of `PATTERN-daemon-wakeups.md` and `PATTERN-gate-farm.md` for farm entries, and of the code for descriptions of the state record and start stamp. I had not read which rule entries list these waits and files.
3. Spans of `PATTERN-daemon-wakeups.md` (the opening rule and the farm entries) and `farmdoc.go:50-62`, to check that the wording of the entries the grep found still holds.
4. A grep of `farmwire/doc.go` for timing text, and a repository-wide grep for the old identifier names. Neither the farmwire package doc nor a stale-name search was in my context.
