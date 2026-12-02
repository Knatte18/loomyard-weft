Findings for the fix-proposal lens, covering the proposals the fixer carried out (F1, F2, F3, F6, F7, F8, F9, F10):

**MEDIUM — F3: the dial-bound comment and the doc line claim a bound the code does not hold**
- Changed text: `dialTimeout` in `internal/farmserve/serve.go`, and the `internal/farmserve/doc.go` line "A dial of one candidate gives up after 15 seconds, so an unreachable candidate delays a pass for no longer than that".
- Summary: the constant's comment says an unreachable candidate holds a pass "for no longer than a caller waits for the farm to dial again". With the 15 s bound, two unreachable candidates ahead of the live one already hold a pass for 30 s, which is `farmlisten.RedialGrace`. Three hold it for 45 s.
- Evidence: `dialer.pass` (`internal/farmserve/dial.go:144-153`) dials `pairing.Candidates` one after another and `continue`s after each failed dial. The finding's premise was a pass held for longer than the grace, and the proposed fix only caps a single dial.
- The `doc.go` wording is true per candidate. The constant's comment states a pass-level guarantee that does not hold.
- Fix: reword the comment to say one candidate's dial is bounded, and leave the pass-level claim out.

**LOW — F10: no check that existing gate tests do not set `gate.farm.tier_parallel` for an undeclared tier**
- Changed text: `decodeFarmTierParallel` now drops an entry for a tier the config does not declare.
- Summary: the old rows in `internal/gateslot/config_test.go` were fixed (the row at line 369 now declares its tiers). The other files that mention `tier_parallel` may load a farm entry for a tier the hub does not declare, and that entry would now be dropped.
- Evidence: a grep for "tier_parallel" in test files lists `internal/configcli/configcli_test.go`, `internal/configcli/configcli_integration_test.go`, `internal/hubreconcile/ensure_integration_test.go`, `internal/loomshed/verifygate_integration_test.go` and `internal/gatecli/test_integration_test.go`. The fixer's tier0 run covered only four packages.
- The listing does not show whether any of these set the farm key. I did not read them.

**No finding — F1:** the expected value is the sorted list `configengine.MachineKeys` returns, as the review says.

**No finding — F2:** `farmLeaser` is gatecli's own interface.

**No finding — F6:** `**Door:** one-way` and `**Blast radius:** gate` passed `lym loom validate-description`.

**No finding — F7:**
- A retry needs `refreshed.since.After(started)`, and a second request starts a later `started`, so the retry cannot loop.
- A request that failed for another cause with the farm on its old connection is not retried, which the new third test row pins.

**No finding — F8:**
- The loop is bounded by `RedialGrace` on the monotonic clock.
- The wait that starts at the first read can run up to `RedialGrace` beyond the grace window. `State.Redialing` ends it earlier on the wall clock whenever the clock is sane.
- A caller handed an error wrapping `errFarmRedialing` falls back, as the review asked.

**No finding — F9:** `current` is always non-nil in the ticker case, because `startWait` runs before the first `select`.

Calls made:
1. Read `internal/farmserve/dial.go` (`dialer.pass`), because my context lacked the dial loop's shape.
2. Searched the tests for "tier_parallel" (same shell call as 1), to find tests that could be affected by F10's new drop.

No throwaway repository created.
