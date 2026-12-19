```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff to the decision record and its added entries.

**Per change → decision**

| Change (plan card) | Traces to |
|---|---|
| dobby rule files, their call sites and rule tables (cards 1–5) | D1 |
| `module.go` `handToModule` split | forced by D1 (card 5) |
| `lockwait.go`, `Deps.FreshLockWait`, `loop.go` (card 6) | D9, D1 |
| dobby `rig_test.go` and harness moves (card 7) | D2 |
| dobby pass, intake/triage, loop and daily-jobs flows; stall chain and relay on `tier0` (cards 8–9) | D3, D4, D9 |
| dobby narrow-test deletions (card 10) | D6, added entry 1 |
| battencli `beamcatchuprules.go`, `dobbyreadrules.go`, `armrules.go` and call sites (cards 11–13) | D1 |
| battencli `tier0` rig and `wiring_test.go` (card 14) | D2, D3 |
| flow rig takes the outliers (card 15) | D2 |
| `tier1` flow trims and deploy table (card 16) | D4, D5 |
| battencli deletions (card 17) | D6, added entries 1 and 3 |
| shed rule files and call sites (cards 18–19) | D1 |
| shed rig, flows and outcome tables (cards 20–21) | D2, D3 |
| shed deletions (card 22) | D6, added entry 1 |
| research preamble and index (card 23) | D8 |
| `filelength_test.go` ratchet lowered | forced by the shrunk `arm.go` and `innerrun.go` |
| `PATTERN-pair-remote.md` citation | forced by a deleted test (scope bullet on citations) |
| comment-wrap `fix:` commits | forced by the comment lint |

I found no unrequested change among the production hunks, docs or ratchet. I did not read the test hunks line by line.

**Per decision → changes**

| Decision | Built by |
|---|---|
| D1 | cards 1–5, 11–13, 18–19 |
| D2 | cards 7, 14, 15, 20 (gap: finding 4) |
| D3 | cards 8, 9, 14, 21 (gap: findings 1–3) |
| D4 | card 8; the only non-`tier0` test left in dobbyengine or battenshed is `seamchild_linux_test.go` |
| D5 | card 16 |
| D6 | cards 10, 17, 22 |
| D7 | guards kept (card 14) |
| D8 | card 23 and the fake deletions |
| D9 | cards 6, 9 |
| D10 | no hunk; `_lym/landing/summary.md` is not written yet, so not filed |
| Added entry 1 (one deletion card per package) | cards 10, 17, 22 |
| Added entry 2 (redundancy run with tier tags) | process only; commit messages cite `tier0` and `tier1` runs |
| Added entry 3 (move wired only-holders) | card 17, incompletely: finding 1 |

**Findings**

1. **MEDIUM, scope** — `internal/battencli/commitstatus_test.go`
   - `TestBattenCommitStatusDeps_SetBoardStatusWritesTheRunsEntry` and `TestStatusPushSpawns_TellTheirLocationAndGateSlug` are wired `tier0` tests. One drives a real board on disk, the other swaps the `spawnStatusPush` seam.
   - Commit `1543a855f` keeps both "since no other test asserts their rule".
   - Added entry 3 says exactly such a test's case moves into `TestBattenCLI_ActsOnEachMovedRule` or a table row and the test is deleted: "no such test stays as a departure from D3".
   - Evidence: the two function bodies, the commit message, `decision-record.md:182-186`.

2. **MEDIUM, scope** — `internal/battencli/hubslots_test.go:58` and `internal/battencli/run_test.go:198-214`
   - `_lym/plan/17-batten-cut.md` step 3 says the wiring test's `HubSlots` case covers `TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone`. It says the same of its catch-up cases and the unreachable, registration and other-failure `catch_up_` rows of `TestRunCmd_ResumeDispositions`.
   - The wiring cases were added (`wiring_test.go:608`), but the old test and the three rows are still there. The same behaviour is now held twice.
   - Commit `1543a855f` lists the `HubSlots` test neither as deleted nor as kept.
   - The other `HubSlots` rows (owned elsewhere, done with no lock, cancelled with pair kept) would need a row or flow holding them before the test goes.

3. **MEDIUM, scope** — `internal/battencli` `tier0` tests
   - D3 says they "keep only pure table tests, the D7 guards and one wiring test".
   - Many wired `tier0` tests remain, for example `TestCancelRun` over its fake, `TestRunCmd_ResumeDispositions`, `TestCleanup` and the `TestWire_*` tests in `wire_seams_test.go`.
   - Added entries 1 and 3 only move tests the redundancy report names, so most of these may be outside what the cards could delete. No ruling or commit message records the gap.
   - Evidence: the `tiergate.Require(t, 0)` listing over `internal/battencli/*_test.go`, `decision-record.md:62-65`.

4. **LOW, scope** — D2 acceptance ("no other `_test.go` file of the three declares a harness or fake type")
   - Still declared outside the rigs: `adoptHoldRun` (`dobbyengine/handover_test.go:125`), `holdScenario` and `holdStep` (`battenshed/stophold_test.go:18`, `:26`), and the stub `heldPanic` (`battencli/inprocess_test.go:20`).
   - `adoptHoldRun` and `holdScenario` wrap a harness and predate the diff. `heldPanic` is a one-test stub, so whether these count as "harness or fake" is a judgement call.

**Tool calls (5)**

1. Test-file types, tiers, the ratchet diff, deleted-test names under `pattern/`, and the plan overview: none were in the manifest.
2. The battencli `tier0` test list, rig receivers and flow names: the test pieces were not read by the parent.
3. Plan cards 17 and 14: the manifest only listed the plan files.
4. Bodies of the kept wired tests and the `catch_up_` rows: test code not in context.
5. The leftover harness types and whether they predate the base: not in context.

I created no throwaway repository.
