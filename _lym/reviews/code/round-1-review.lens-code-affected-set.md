```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set lens. For each change in the diff, find what reads, calls, asserts or describes it, and report each member the diff leaves wrong.

**Per change, the set found:**

- **`newRunHistory` gains a `since` parameter.** `ChooseMachine` (`chooser.go:219`) is its only caller and is updated. It has no other caller in `internal` or `cmd`. Covered.
- **The run history now drops runs that started over a day before `Placement.Now`.** Its consumers:
  - `ChooseMachine`'s own run time on each host: covered by the new table row.
  - `localWait`'s holder and waiter figures (`chooser.go:269`, `:277`): reached, but no doc or test changes. See finding 3.
  - The lease request's `ExpectedSeconds`, which `startWait` takes from `choice.FarmRunTime` (`internal/gatecli/farmchoice.go:282`). Other callers' `farmWait` reads it back from the farm's queue report (`chooser.go:287`, `:298`). See finding 3.
  - Callers that seed run records:
    - `TestChooseMachine` rows: updated so every record starts `ago(time.Hour)`. Covered.
    - `internal/gatecli/farmrun_integration_linux_test.go:1006-1012`: already sets `Start` to 1–2 h before now. Unaffected.
    - `internal/gatecli/farmchoice_test.go:177`, `:212`: use an empty `t.TempDir()` run log. Unaffected.
    - Production writers of `Start`: `tierrun.go:402` sets it to the run's start, and `farmattempt.go:532` to the time the farm lease was granted, both on this machine's clock. `choiceNow` (`run.go:576`) is `time.Now()`. Comparable. Records with a zero `Start` are build or carried records, which are filtered anyway.
- **Docs that describe how a run time is derived:**
  - The `ChooseMachine` doc (`chooser.go:202`) and the `historyMaxAge` comment (`chooser.go:30-32`): updated and accurate.
  - The `internal/gateslot` package doc (`doc.go` new lines): updated, but overstates the bound. See finding 2.
  - `docs/overview.md`, `pattern/` and `PATTERN.md`, specs and stencils: none describe the run-time derivation. The only mention is `docs/research/gate/septim-farm-trial-2026-12-02.md:106`, a dated trial report that stays true. Nothing to change.
- **PATTERN rules:** no declared PATTERN changes, so nothing to land. PATTERN-code-conventions wants a value that can go stale held as one named constant, and the bound is the named constant `historyMaxAge`. Covered.
- **Commit message:** it carries a `Root-Cause:` trailer and no `Pattern-Departure:` trailer. Its narrative is contradicted by the run log. See finding 1.

**Findings**

1. **MEDIUM, consistency.** Location: commit 527ab1fc6 message, and the "Cause" section of `_lym/landing/summary.md`.
   - **Summary:** the message says the run "never ran on the farm, [so] no newer run replaced the figure, which held until the run log's 14-day retention dropped it". The summary says every weighing before 08:52 picked this machine.
   - **What the run log shows:** five whole `finalize` tier2 runs went to septim before tier2's farm setting was turned off (the 09:02 cut-off):

     | Record file (UTC) | Start (+0100) | Wall |
     |---|---|---|
     | `20261204T074519Z-tier2` | 08:43:28 | 110 s |
     | `20261204T075123Z-tier2` | 08:48:45 | 158 s |
     | `20261204T075135Z-tier2` | 08:49:40 | 105 s |
     | `20261204T075545Z-tier2` | 08:54:13 | 82 s |
     | `20261204T080431Z-tier2` | 09:02:49 | 101 s |

     So the stale 458 s figure was replaced once three new farm runs of the key existed, and not every weighing before 08:52 picked this machine. The lock-out was real from 07:24 to 08:38, but it was broken by local congestion, not held by retention.
   - **Evidence:** `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs` tier2 records.
   - **Fix:** restate the cause as a lock-out that lasts while local waits stay short, and drop the 14-day claim.

2. **LOW, consistency.** Location: `internal/gateslot/doc.go`, the added lines after line 79.
   - **Summary:** "so a figure from before a change to a host's setup cannot keep runs off that host" overstates the bound.
   - **Why:** a figure from runs under a day old still keeps runs off the host for up to `historyMaxAge`. The `historyMaxAge` comment (`chooser.go:30-32`) states the bounded effect correctly.
   - **Fix:** say such a figure keeps runs off that host for at most a day.

3. **LOW, design.** Location: `internal/gateslot/chooser.go:219`, as its consumers read it.
   - **Summary:** the bound also changes what `localWait` and the farm's queue get, and nothing documents or tests that.
   - **Detail:**
     - Once a host's runs of a key age out, that host's figure falls back to its recent runs of the tier under other keys.
     - For a whole Finalize tier2 run on septim that is the targeted runs' ~7 s, which the test row pins as `wantFarmRT: 7 * second`, against roughly 100 s actual.
     - That figure goes out as the lease request's `ExpectedSeconds` (`farmchoice.go:282`). Every other weigher's `farmWait` reads it (`chooser.go:287`, `:298`) and expects the farm to free within seconds. This holds until the farm has three runs of the key within the day, so the "unless the farm is busier" half of the goal is misjudged in the meantime.
     - A local holder whose tier has no run within the day on either host now reads as freeing now in `localWait` (`chooser.go:269`). Before, it used its older figure. tier3 runs on only a few days (11-29, 12-03), and tier4 had none on several days.
   - **Fix:** keep the bound for picking a machine, but describe or limit these effects on the other consumers.

**Tool calls**

1. grep for tests seeding `RunRecord`, and for docs or specs describing the run time: the manifest had no test-fixture or doc sweep.
2. grep of the farm integration test for record seeding and `Start`: it writes run records the bound now filters.
3. sed of the integration test's seeding block (lines 995–1075) and grep of `farmchoice_test.go`: to confirm the seeded `Start` values.
4. grep of docs, `pattern/`, `PATTERN.md`, stencils and specs for the machine choice: to find docs the bound could make stale.

I created no throwaway repositories.
