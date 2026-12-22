```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the decision record's changes.

**Paths traced**

| Decision | State and path | Verdict |
|---|---|---|
| D3 step 1 | The spent-fixer halt is written to the attempt record. `returningFromFixer` and `gateAndFix` read it on resume. | Survives: `Judged` and `Baseline` are empty, so a later pass is not treated as a returning fixer. |
| D3 step 2 | The verified-tree record and the clean check before and after the merge-in | Survives |
| D3 step 3 | The parent's tips are read by `parentMergeTip` without the lock, then by `syncParent` under it. | Survives: with no upstream, the lock-free merge takes the local tip and the second fetching read can move the parent. |
| D3 step 4 | The same two reads, with an upstream set | **Breaks for a diverged parent** (finding 1) |
| D3 step 5 | The merge-in base file, read by `removeLeftovers` in both merge passes | Survives, if the resumed `Finalize` keeps the same path |
| D4 | The ledger entry, read by `refuseWhileLandingStands` and dropped after the removal | Survives |
| D4 | The account row, dropped by `dropAccountRow` | Survives |
| D4 | Run mail, dropped only through a process-wide installed dropper | **Breaks** (finding 2) |
| D4 | The loop's pid-file mark, written by `holdLoopLock` and restored by its release | Survives |
| D5 | `spawnPairPush`, replaced in `TestMain` | Survives |
| D9 | `Push` users in fixtures moved to `PushRebaseFree` | Survives: it also sets the upstream. The fixtures I have in context push from an up-to-date clone. |
| D9 | `pushSleep`, read by `pushPlainWithRetry` | Survives, once the call passes a real sleep |
| D9 | `CodeHasOrigin`: one production write, no read. The origin lookup before it still decides the early return. | Survives |
| D9 | `SeedDropped`: written by production at `replay.go:528`, read only in tests | Survives |
| D9 | Queue upkeep order. `parentMergeTip` also runs `Backstop` alone, earlier. | Survives |
| D10 | Both callers of `configChangeNotice`, and the read of the changes before the merge | Survives |
| D12 | The `package_costs` latest row, written by every kept gate run | **Breaks** (finding 3) |

**Findings**

1. **MEDIUM, design.** Location: `decision-record.md`, D3 step 4 and its acceptance criterion.
   - **Summary:** The record says a diverged parent "stops the landing before any merge", but the lock-free pass has already merged by then.
     For a diverged parent, `parentMergeTip` returns the upstream tip, and `mergeUnlocked` merges it into the task worktree. `syncParent` stops the run only later, under the lock.
     The task branch therefore keeps a merge of the diverged upstream commit.
     The step "undoes both states after it", which speaks only of the parent. If that task pair is landed or resumed later in the flow, it carries the upstream commit onto the parent.
   - **Fix:** Say that it stops before any merge into the parent, after the lock-free merge-in. Give the step a task pair no later step lands, or have it reset the task branch too.
   - **Evidence:** `internal/landingshed/parentmerge.go`, the `ParentEqual, ParentBehind, ParentDiverged` case; `internal/landingshed/finalize.go:441-500` (`mergeUnlocked`) and `:826` (`syncParent`). `TestFinalize_LockFirstAndFastForward` words it as "want the lock-free merge-in alone".

2. **MEDIUM, design.** Location: `decision-record.md`, D4, `TestRun_RemovalsEndTheSessionAndRemoveThePair`.
   - **Summary:** The flow is to assert that the run mail is gone, but nothing in this test binary drops mail.
     `dropPairRunMail` returns at once when no dropper is installed, and the only production installer is called from `cmd/lym/main.go`.
     The dropper is process-wide state, and the flow calls `t.Parallel()`, as do the other two tier2 flows.
     The test D4 deletes for this was deliberately not parallel and installed a stand-in. The record does not say how the flow gets a dropper.
     A stand-in there meets the "no new fake" constraint, and other parallel removals would also call it.
   - **Fix:** State that the flow installs the real dropper through `orchcli.InstallRunMailDropper` and how that is safe beside parallel flows. Otherwise, drop the mail assertion and list the run-mail test as going with nothing in its place.
   - **Evidence:** `internal/pairteardown/runmail.go:20` and `dropPairRunMail`; `cmd/lym/main.go:287`; `internal/orchcli/runmail.go:18-19`; `internal/pairteardown/teardown_integration_test.go:253,323,406`; `internal/pairteardown/runmail_test.go`.

3. **MEDIUM, design.** Location: `decision-record.md`, D12 and "Figures today".
   - **Summary:** The `package_costs` latest row does not belong to the part that ran the gate.
     The report keeps the newest cost per package and tier across all kept records, and it narrows them only by the slug and since filters. D12 names neither.
     Another worktree's gate run overwrites the row, and so does the part's own later run with a `-run` filter, since the loop does not check for one.
     The `measured` time shows that a row is new, not whose tree or which tests it measured.
     The row is already unlike the record's table, from later runs the same day:

     | Package | Record's table | Row now |
     |---|---|---|
     | `fabriccli` | 2,733 | 3,054 |
     | `pairteardown` | 1,906 | 2,528 |
     | `landingshed` | 1,073 | 1,119 |
     | `gitrepo` | 3,282 | 3,407 |

     I did not check which tree those runs measured.
     D12 decides on this number whether a part lands or is given up, so a foreign row can wrongly pass or fail a part.
   - **Fix:** Read the report narrowed to the part's own slug, right after the whole-package run, and match `measured` to that run's start. Or take the cost line of that run's own log, as the support log's Turn 3 did. Take the before figure the same way on the part's own base.
   - **Evidence:** `internal/gatecli/report.go:252-262` and `:328-333`; output of `lym gate report --since 2026-12-22`.

**Tool calls**

1. Searched for the code behind `package_costs`; my context held only its output.
2. Read `newFinalizeAt`, the flow and `mergeParent`; my context had the first two only as a summary and lacked the third.
3. Read `pairbranch.go`, the run-mail installers, the tier2 flows' parallel calls and the `pushSleep` and `SeedDropped` sites; the installers and `dropPairRunMail` were not in context.
4. Read `Finalize.Call` and `mergeUnlocked`; my context started after them.
5. Read the loop in `report.go` that picks the latest cost, and the current rows; call 1 showed only the types.

I created no throwaway repository.
