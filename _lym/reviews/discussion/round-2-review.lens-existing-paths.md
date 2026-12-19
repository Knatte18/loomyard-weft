```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code that already runs against the paths each decision changes, through D2, D4 and D7 and the guards they name.

**Paths traced, per decision**

- **D2, Bouncer `settleUndecided`:** survives. The `budgetReached` and `atHardCap` reads come first, then `readEscalation`. `LiveRed` is read through `liveRedDetail` only on the auto-accept branch, and its state is captured and handed to `escalateRecording`, so there is no second read. D2's staging rule and the named `LiveRed` and `Bounces` calls keep this.
- **D2, `settleUnconverged` continue branch:** survives. `ensureFocus(round + 1)` writes before `budgetReached` calls the `Bounces` seam (bouncer.go:1333-1334). D2's "after an effect of the same call keeps its order" covers it.
- **D2, `settleUnconverged` hard-cap path:** survives. The path runs `retireContinue`, then `escalate`, then `escalateRecording`. `readEscalation` runs after the archive, `OnHalt` runs before `state()`, and `state()` calls `LiveRed` again (bouncer.go:1328-1331, 1663-1680). The general ordering rule covers it, and the Review: D2 criterion checks it.
- **D2, `softCapRule`:** survives. It reads the review row, then the ledger, then `liveRedDetail` on the accept branch. The previous round's decision and ledger are read only when `round >= 2` and on the recorded-continue branch. These are named in D2.
- **D2, `atHardCap` → `grantedHardCap` file read:** survives. It is called on several branches; it is not named, but the general rule covers it.
- **D2, `sheddriver` wake-stamp cases:** breaks (F-EP1).
- **D2 bound vs `cmd/lym/daemonwakeups_test.go`:** survives.
  - `wakeRestartGap` already sits in `internal/sheddriver/driverules.go:27`, which is not on the list.
  - The waiter's constants in `internal/shedverbs/loopwait.go:32-36` are on the list. D2's bound keeps them there.
- **D2 ratchet entries:** survive. `internal/shedadapters/bouncer.go` is listed at 2272 and `internal/sheddriver/drive.go` at 1035 (`cmd/lym/filelength_test.go:48-49`). D2 lowers each entry, or removes it once the file is under the cap.
- **D4 `loomshed`, tree-sitter link guard:** survives. The entry reads "its gate tests assert resolve-backed findings through planglyph.NewSlottedIndex" (`cmd/lym/treesitterlink_integration_test.go:27`), and D4 keeps such a flow.
- **D4 `loomshed`, red-first `exempt()` merge-base read:** breaks (F-EP2).
- **D4 `loomshed`, red-first hold and final via `verifytree.HeadTree`:** survives. These stay in the tier1 table.
- **D7, later card gates or Finalize `tier1` calls:** survive. They replace each package's newest `package_costs` row (report.go:328-332), but that row is still after the cut, and a cached call writes no row.
- **D4 `sheddriver`, nil `CommitRecords`:** survives. `commitRecords` returns when the seam is unset (drive.go:932-933), and D4 keeps that row.

**Findings**

**F-EP1 — BLOCKING, design, `_lym/discussion/decision-record.md:70-71` (D2's `sheddriver` bullet)**
- Summary: D2 sends the wake-stamp cases of `TestGoDriver_Settle` to rows of existing pure functions, "such as the repair count and the last re-step". Neither of those decides the wake restart.
- Where the rule lives: the method `goDriver.facts` holds it (drive.go:780-786).
  - It calls the `CompletedWake` seam only when `RepairCount > 0`.
  - It restarts the count when `stamp.Sub(last) >= wakeRestartGap`.
  - It leaves the count unchanged when the seam read fails.
- What the record leaves open: `repairCount` and `lastRestepAt` (driverules.go:271-292) only count records and find the latest one. No pure function holds the restart, the seam-only-when-counted branch or the error branch.
- D4's `sheddriver` flow table names re-step, tackler, arbiter, hand-back and nil-group rows, and no wake row.
- Effect: the wake-restart rule has no home. It decides re-step versus tackler at the repair cap, which is run state. It ends up either untested or a D2 move the bullet does not ask for.
- Fix: in D2's `sheddriver` bullet, the wake-restart decision (the gap comparison and its seam-read-error branch) moves out of `goDriver.facts` into a pure function with its own tier0 rows. The `CompletedWake` read stays in `facts`, on its `RepairCount > 0` branch.
- Evidence: `internal/sheddriver/drive.go:114-116`, `780-786`; `internal/sheddriver/driverules.go:27`, `271-292`; `internal/sheddriver/drive_test.go:408-450`.

**F-EP2 — BLOCKING, design, `_lym/discussion/decision-record.md:97-100` (D4's `loomshed` tier1 red-first table)**
- Summary: the tier1 red-first table keeps only the hold and the final on the held tree. The per-label, record and exit-code cases go to tier0 rows.
- What is left out: two cases that need real git. They are "a diff from the merge base that changes only prose passes with no record and runs nothing" and "a diff that changes code beside prose still runs the check and holds". The record puts them in neither place.
- The code path: `exempt()` reads the merge base and then `gitrepo.New(g.worktreeRoot).ChangedPaths(base, "HEAD", ...)` before `gateslot.ProseOnly`.
- Effect: a tier0 row over a fact struct can pin `ProseOnly`, but no kept test drives the base..HEAD read. That read decides whether a bug fix skips the red-first gate, which risks landing an unproven fix.
- Fix: in D4's tier1 red-first table, add the prose-only and code-beside-prose diff cases as the cases that need real git.
- Evidence: `internal/loomshed/redfirstgate.go:183-224`; `internal/loomshed/redfirstgate_test.go:81-97`.

**Tool calls**
1. `internal/loomshed/redfirstgate.go:97-260`: my context held only the function list, not the `exempt`, `verify` and hold paths.
2. Grep of the three `cmd/lym` guard files for the six packages: I needed the wait-file list, ratchet and link entries that D2 and D4 depend on.
3. Grep of `internal/sheddriver/drive.go`: to find where the wake-stamp and repair-count facts are computed.
4. Grep for the `wakeRestartGap` definition and the duration constants in `internal/shedverbs/loopwait.go`: to check D2's duration-literal bound.

I created no throwaway repository.
