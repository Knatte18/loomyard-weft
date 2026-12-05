```yaml
lens: guard-reach
outcome: reported
```

guard-reach: checks whether each guard, refusal or branch on a pending card (6 and 8) can be reached from a real entry point.

**Per guard, reachable or not**

- **Card 6, `resultsFileChunks` on a missing file: reachable.**
  A pytest that exits 4 on a failed `conftest.py` import writes no XML, and `runSession.run` gets that result with `ok` true.
- **Card 6, `resultsFileChunks` on a link out of the run directory or a non-regular file: reachable.**
  The command controls `"$LYM_JUNIT_FILE"`, and `os.OpenInRoot` refuses the link (`runsession.go:45`).
- **Card 6, `resultsFileChunks` on a file over the limit: reachable.**
  A suite whose XML passes 32 MiB triggers it (`runsession.go:53-55`).
- **Card 6, `ok && request.JUnitResults` gate in `runSession.run`: reachable.**
  A runner that gives no result sends nothing, and the hub already reads that run as no verdict (`runsession.go:148`).
- **Card 6, `s.sendResults != nil` ("nil to send none"): not reachable in production.**
  The only production construction, `connection.startRun` (`connection.go:405-422`), always sets it.
  Only the test construction at `runsession_integration_linux_test.go:60` leaves it nil.
- **Card 8, `farmResultsFile.ReceiveResults` refusing a gap: reachable.**
  Card 7's relay drops a body that does not decode, so later chunks arrive past a gap.
  The card's claimed outcome (incomplete file, so no verdict) is not reachable; see finding 1.
- **Card 8, `ReceiveResults` refusing a chunk past `MaxResultsFileBytes`: reachable only from a misbehaving peer.**
  Card 6's farm never sends a file over the cap (`runsession.go:53`).
  This validates a message from another process, so it is allowed and is not a finding.
  Its claimed outcome is not reachable, for the same reason as the gap guard.
- **Card 8, "finished with a result and the file is incomplete → `noVerdictResult`": reachable.**
  A missing, linked or oversized file on the farm sends no chunk, the run still ends with a result, and the `finished` case runs (`farmattempt.go:547-552`).
- **Card 8, a complete file judged through `readInvocation`, so exit 5 reads as 0: reachable.**
  It is on the normal `finished` path ahead of `finishTierRun` (`farmattempt.go:578`).
- **Card 8, `farmBar` row keeping a junit tier with two or more invocations local: reachable, with a caveat.**
  Only a hub whose scoper names a farm language gets past the early `farmLanguage(cfg.Scoper) == ""` row (`farmroute.go:166`).
  No Python scoper row exists; the `go`, `none` and dotnet rows are the only ones with `FarmLanguage` set (`scoper.go:108-114`).
  So the row is reached by a pytest tier on such a hub, which is the same place the farm path itself is reached.
- **Own `--junit-xml`/`--junitxml` refusal on the farm path (card 4, done): held.**
  `resultsArgsRefusal` runs on the call's own args at `tiers.go:164` as well as at `tierrun.go:742`, so the site does not recur unguarded on the farm path, assuming `tiers.go:164` runs before the farm routing.
  I did not read the code around that line.

**Findings**

1. **MEDIUM, consistency.** Location: `_lym/plan/08-farm-junit-attempt.md`, the `farmResultsFile.ReceiveResults` paragraph.
   - Summary: a chunk the receiver refuses ends as a fallback with no record, not as the no-verdict incomplete file the card describes.
   - The card says `ReceiveResults` "refuses a chunk whose offset is not the bytes written so far or that passes `farmwire.MaxResultsFileBytes`, and the file is then incomplete", and that an incomplete file of a run that finished with a result gets `noVerdictResult`.
   - Card 7's `FarmResultsReceiver` contract ends the run on a receiver error: `readRun` returns `farmRunEnd{outputErr: err}` (`internal/gateslot/farmlease.go:193-196`).
   - `Run` then returns `RunResult{}, false, error` (`farmlease.go:146-147`), so the run never finishes with a result.
   - In `runFarmAttempt` that lands in `case err != nil: return tierResult{fallback: err.Error()}` (`internal/gatecli/farmattempt.go`, the switch after `lease.Run`).
   - A fallback means "nothing ran" and carries no record, so the farm run's record (host, guard kills, transfer time) is lost, and the cause names an output-write failure rather than the missing JUnit file.
   - Fix: card 8 states that `ReceiveResults` returns nil on a gap or a cap breach and marks the file incomplete, ignoring later chunks.
     The run then finishes with its result and reaches the incomplete-file `noVerdictResult`.
     Alternatively, card 8 has `runFarmAttempt` map the receiver's error to that no-verdict cause.
2. **NIT, design.** Location: `_lym/plan/06-farm-results-send.md`, `runSession gains sendResults func([]farmwire.ResultsChunk), nil to send none`.
   - Summary: the nil branch is for a state production never has.
   - `connection.startRun` always sets `sendResults` (`internal/farmserve/connection.go:418`), and only a test construction leaves it nil (`internal/farmserve/runsession_integration_linux_test.go:60`).
   - The `s.sendResults != nil` check in `runSession.run` (`internal/farmserve/runsession.go:148`) handles a case the code's own guarantees rule out in production.
   - Fix: drop "nil to send none" from the card's rule.
     Card 6 is pending, and its code is already built, so the check comes out of `runsession.go` and the test sets a no-op func.

**Tool calls**

1. `sed` of `farmattempt.go:520-640` and `farmroute.go:150-200`, plus a grep of `runFarmAttempt`/`farmBar` callers: to see what `runFarmAttempt` does with `lease.Run`'s result, the `farmBar` rows, and the entry points. The manifest held only the start of `runFarmAttempt`.
2. A grep of `outputErr` and `farmlease.go:120-175`, plus greps of the junit refusal site, `farmLanguage` and `runSession{` constructions: to trace how `Run` reports a receiver error. The manifest held only `readRun`'s diff.
3. `trx.go:60-85` and grep of the `FarmLanguage` and `Language` constants: to check the refusal's shape and which scopers can reach the farm.
4. A grep of `conflictingResultsWord(` call sites: to find which function runs the refusal.
5. A grep of `resultsArgsRefusal(` call sites: to check whether the farm path is guarded too.

I created no throwaway repositories.
