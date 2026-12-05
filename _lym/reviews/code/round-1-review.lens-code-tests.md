```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests, judging whether each critical behaviour the diff adds or fixes has a test that would fail if it broke.

**Per critical behaviour, the test that pins it:**

1. **A budget re-run the farm refuses runs on local slots, and no budget finding stands.**
   Pinned by the new `refusedRerun` row in `internal/gatecli/farmroute_integration_linux_test.go:194-207`, checked at `:356-361`.
   The package takes 5 s on the farm and 0.5 s in the prime. The row asserts both times as literals, a `BudgetNoticeRerunUnder` notice, no finding and one local attempt, so the expected values are independent of the code.
   `executor.observe` (`:240-245`) fails if the farm lease is still held during the local attempt, which pins the order of release and local acquire.
   The existing assertion `leaser.runs == 2 && !ranAfterRelease` and the old findings check (now the `case` at `:362-366`) are both kept. Nothing is loosened.
2. **A void re-run when no local slots can be taken.** No test. This is a rare branch and not critical, so it is no finding.
3. **A handoff naming another slot count drains the running server, and the replacement offers the new count.**
   Pinned by the slot row of `TestHandoff` (`internal/farmserve/handoff_integration_linux_test.go:139-142`). It asserts `record.Farms[0].Slots == 2`, a literal.
   The version row keeps every earlier assertion. The third start now passes `-slots 1`, which still exercises the refusal from a draining server, so nothing is loosened.
4. **A start naming no slot count joins whatever count the running server offers.** This broke before and was fixed in 3825caa. In effect it has no test (finding 1).
5. **The `Handoff` wire field is optional and omitted at zero.** Pinned by the field-name pin `"slots,omitempty"` at `internal/farmwire/pairing_test.go:184`.
6. **The hub's start fires only on a different configured count.** `TestOffersSlots` (`internal/gatecli/farm_test.go:576-597`) is a tier0 table test of a helper. No broader test reaches `startFarmOverSSH`, which needs SSH, so the helper test is not redundant and is no finding.

**Findings:**

1. **MEDIUM, design, at `internal/farmserve/handoff_integration_linux_test.go:81-98`.** No test fails if a start that names no slot count drains the running server again (the bug 3825caa fixed).
   - The join subtest starts the first server with 1 slot (`ConnectFarm(t, binary, 1, …)`) and the second with no `-slots`.
   - The second server's resolved count is `DefaultSlots(runtime.NumCPU())`, which is `max(1, threads/8)` (`internal/farmserve/serve.go:28,128-130`). That is 1 on any machine with fewer than 16 threads; this machine has 12 (`nproc`).
   - So if a handoff sent the resolved count in place of `NamedSlots`, its count would equal the running server's and the test would still pass.
   - Fix: start the join subtest's first server with a count that the second start's default cannot match, such as `farmserve.DefaultSlots(runtime.NumCPU())+1`. A handoff that sent the resolved count would then drain, and the existing `exit 0 … serves the pairing` assertion would fail.

**Tool calls:**
- Grepped the tests for `startFarmOverSSH`, `offersSlots` and `TestFarmStartDue`: my context did not show whether any test reaches the hub's start path.
- Read `TestFarmStartDue` (`farm_test.go:540-575`): to judge whether `TestOffersSlots` could be merged into it.
- Grepped `threadsPerSlot` and ran `nproc`: to check whether the join subtest's default count can differ from 1.

I created no throwaway repositories.
