```yaml
lens: code-tests
outcome: reported
```

I reviewed the diff through the code-tests lens. Every critical behaviour it changes still has a test, and I found one LOW gap, where a wiring check moved from a live test to tier0.

**Per critical behaviour, the test that pins it:**
- **Whether a run landed** (the Finalize-done read from the task's status history, which decides whether the claim becomes done or draft): `TestClaimReads/TaskStatusHistory` at tier0, in `internal/pairteardown/claim_test.go:78-103`. The rows cover no status file, Finalize done and Finalize stuck. The landed-to-`write=done` sequence is pinned by `TestTeardown_CallSequence` row `LandedFromTheChildReadMarksDone` (`teardown_test.go:~652`).
- **Batten's seed and status read** (a running batten run must keep the claim): `TestClaimReads/BattenSeedAndStatus` at tier0 (`claim_test.go:105-137`). The running-to-no-write settlement is pinned by `TestTeardown_CallSequence` row `RunningBattenRunIsHeldWithNoWrite` (`teardown_test.go:~727-735`). The dead-process case is pinned by the `settleBoardClaim` test at `teardown_test.go:1239`.
- **The real board write after a removal** (run status to draft): the live step `EndsTheSessionRemovesThePairAndLeavesAnUnseededRunsClaimDraft` (`teardown_integration_test.go:374-387`). The `done` value goes through the same `writeBoardClaim` path and is pinned at tier0 by `write=done` rows.
- **Refusals leave the session, the strand and the sibling alone** (dirty task, dirty sibling, busy driver): `TestRun_RefusalsLeaveTheSessionAndStrandsLive`. `requireUntouched` checks the session and the strand. The sibling's tip is checked by `RevParse`, which also fails if the sibling worktree is gone, so the dropped `os.Stat(sibling)` check is still held. The busy-refusal messages are asserted as before.
- **Removal, the retiring-driver wait with its archived report, the live loop, the handed-over pair and the hand-removed worktree with its socket file going:** carried over into the two removal tests unchanged.
- **`lym board serve` beside a running server** (exit 0, running true, nothing written): `TestRunServe_BesideARunningServerReportsItRunning` at tier0 (`serveopts_test.go`). That `boardserve.Run` returns `ErrRunning` and writes nothing under a held lock is pinned by `boardserve/run_test.go:341-355`.
- **The board server's real start and its reuse:** `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt` at tier1. It checks `started`, the tokenless address, the launcher, the server's cwd, then `started` false and the same address on the second open.

**Findings:**

1. LOW, design. Location: `internal/pairteardown/teardown_integration_test.go`, the removed step `BoardClaimIsLeftWhileBattensRunIsRunning`.
   - Summary: no live test now shows that a Teardown built with `pairteardown.New(h.Location)` reads batten's seed at the hub's prime.
   - Before, that step wrote the seed with `shedrun.WriteSeed(h.Location, …)` and asserted the claim was kept. The tier0 `BattenSeedAndStatus` rows build `&Teardown{prime: prime}` directly, so they skip the step where `New` sets up the prime.
   - If that location broke, a running batten run would read as unseeded and its claim would be cleared to draft, a corrupted run state.
   - The risk is small: `t.prime` is `New`'s argument, and the live draft step reaches `t.prime.HubPath` for the board.
   - Evidence: `claim_test.go:131`. A grep of every `*_integration_test.go` in the package finds no `WriteSeed`.
   - Fix: optional. Add a batten seed at `h.Location` with a running status to one live removal step and assert the claim is kept, or accept the gap.

No narrow-test findings. `TestClaimReads` keeps both reads as row tables under one test, and the new boardcli tier0 test covers a mapping that no existing test covers.

Tool calls:
1. Ran `sed`/`grep` on `internal/pairteardown/teardown_test.go` lines 645-745 to read the `TestTeardown_CallSequence` claim rows. My context had only the grep hits, not the rows' expected calls.
2. Grepped every `*_integration_test.go` in `internal/pairteardown` for `WriteSeed`/`battenRun`/`func Test`, to see whether another live test still writes a batten seed. My context did not show those files.

I created no throwaway repositories.
