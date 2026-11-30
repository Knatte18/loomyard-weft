```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked every decision, acceptance criterion and Intent branch against the planned test rows, working from my context with no further tool calls. The findings below are the gaps.

**MEDIUM**
- **D4 (drain causes):** no row drives a drain on a replaced binary, or on a `gate.farm.listen` other than the bound one. Only `gate.farm.enabled` off is driven. Evidence: card 9 Intent wires three causes into `runFarmListen`; the `TestSocket` drain row uses an injected `Draining`; the card 12 `TestFarmListenerStartsOnceAndDrains` row covers enabled-off only. D4 names the replaced binary first.
- **D6 / D17 (farm not up):** no row covers both keys set, no farm connected, and the call printing its cause and running locally. Evidence: card 12 `acquireFarm` goes on "only when a farm is up and the listener does not drain". The `TestRunFarmFallsBackAndRerunsLocally` rows start at "a refused lease", and `TestFarmRunStaysLocal` covers unset keys only.
- **D17 (failed tree send):** the pre-run failure "a failed tree send" has no row. A send failure is also not separated from a mid-run loss, so the no-verdict path could be taken where local fallback is meant. Evidence: card 12 Intent's pre-run list; no tier0 or tier1 row sends a failing `farmTree`.
- **D12 (caller deadline):** the caller's own deadline of timeout plus twice the grace, ending the attempt as no verdict, has no row. Evidence: card 11 Intent; `TestRunFarmAttempt` rows cover no result and the low-free-space flag, never a lease that outlives the deadline.
- **D12 (farm-side runner kill):** the farm's kill of a runner that outlives timeout plus twice the grace has no row, nor does its stdin close, grace wait and process-group kill on `FrameRunCancel`. Evidence: card 7 Intent defers "the run session's ends" to card 12, but card 12's tier1 rows cover cut, stall, stray file and run-directory removal, not the deadline kill.
- **D12 / D10 (low-free-space sampler):** no row makes the farm's sampler set the flag. Every flag row uses a scripted result. Evidence: card 7 Intent's 256 MB sampler; the card 11 and card 12 tier0 rows script the flag.
- **D10 (remount refused):** a remount the kernel refuses (logged at Warn, start goes on) has no row. The record notes it reproduces inside `unshare -Urm`, so a row is feasible. Evidence: card 5 Intent; `ramroot_integration_linux_test.go` covers only the successful remount and the sweep.
- **Card 7 (tar refusal):** the tar unpack's refusal of an entry whose path leaves `tree` has no row. This is a trust-boundary branch. Evidence: card 7 Intent "refusing an entry whose path leaves it".
- **Card 4 (prebuild failure):** `RunAttempt`'s refusal on a failed prebuild has no row. Neither does its 128+signal exit mapping for a crash signal, so card 11's 134-exit row rests on a scripted value the runner is never shown to produce. Evidence: card 4 Intent bullets 2 and 4; `attempt_integration_test.go` rows.
- **D14 (wait record host):** the wait record's farm host has no row, neither when written by `acquireFarm` nor when read by status. Evidence: card 10 adds `gateslot#Wait` `Host`; card 12 writes it; the card 13 rows cover the farm object only.
- **D14 (expected run time):** the request "sends its expected farm run time (D15)", and the Goal takes D14 whole. Card 12 always sends 0, and no card says D15's estimate is out of this part. Evidence: card 12 Intent "an expected run time of 0"; decision record D14 line 1.
- **D4 (socket location):** the record puts the unix socket "under the hub's gate directory". Card 9 puts it in the farm directory under the hub scratch `.lym` (`lymdirs.FarmListenerSocketName`), not the gate directory (`gateslot.Dir`). The card does not state the departure. Evidence: card 9 Intent "`Paths` gains `Socket`, … in the farm directory".

**LOW**
- **D18 (local slot host):** no row asserts the `host` on a local held slot in `lym gate status`. Evidence: card 13 rows.
- **D18 / card 13 (down reasons):** the "no live listener" and "bind cause" reasons have no row. Evidence: the card 13 row list.
- **D18 (`WallSec`):** `WallSec` spanning grant to result, transfer included, is asserted by no row. Evidence: the `TestRunFarmAttempt` passing row asserts host and transfer seconds only.
- **Card 3 (`StampFlags`):** neither branch of `StampFlags` has a row: an empty revision giving `-buildvcs=false` alone, and the `-X` argument form. Evidence: card 3 rows extend `TestIdentityOf` only.
- **Card 2 (`ExcludePatterns`):** an unset `core.excludesFile` or a missing file has no row, and neither does a gitlink being left out. Evidence: the card 2 test rows.
- **Card 6 (undecoded request):** a request that does not decode (exit 1, no result) has no row. Evidence: the card 6 rows.
- **Card 8 (cancel while queued):** a lease whose ctx ends while queued has no row, which would check it sends `FrameRunCancel`. Evidence: card 8 Intent; the card 9 row covers release mid-run only.
- **Card 9 (stale socket):** removing a socket file a dead listener left has no row. Evidence: card 9 Intent.
- **Card 12 (listener start failure):** `ensureFarmListener`'s failed start, printing one line and running locally, has no row. Evidence: card 12 Intent.
- **D17 (shortage and slice pressure):** a farm attempt ending on a shortage or slice pressure, rerun locally, has no row; only crash and low free space have one. Evidence: the card 12 tier0 rows.
- **D12 acceptance (output match):** the criterion says "output and failure report match". `TestFarmRunMatchesLocal` compares the failure report only. Evidence: card 12 row text.
- **D12 (watchdog flag):** the watchdog-off-for-`-bench`/`-fuzz` flag sent with the request has no `TestFarmRunRequest` row. Evidence: card 11 rows.

No further tool calls were made.
