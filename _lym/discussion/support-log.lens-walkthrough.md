```yaml
lens: walkthrough
outcome: reported
```

Task: run each decision's mechanism end to end on one concrete case and check the end state against its purpose.

**Findings**

1. **MEDIUM, D3 step 3 and its acceptance criterion: a run landing alone is not "gated again" when the parent moves.**
   - The first merge pass takes no lock and runs no gate unless another live run holds the lock.
   - The existing flow `aRunLandsAlone` shows this: the merges are seen as `[unlocked, locked]`, with exactly one gate run, under the lock.
   - If the parent moves during the lock-free merge, the run merges again and gates once, over the moved tree. A test expecting two gate runs would fail.
   - Fix: state the end as "the one gate runs over a tree that holds the parent's new commit, and only that tree lands". To pin a true second gate, the step needs another live lock holder so that pre-verify runs.

2. **MEDIUM, D9 against D5: `spawnPairPush` cannot go.**
   - `TestMain` in `internal/fabriccli/testmain_test.go` replaces it for the whole binary. Its comment gives the reason: a detached push would fork the test binary, and the tests read the pushed branches on the remote.
   - D5 keeps and extends flows that run `lym fabric add` (`--parent` in `TestCommand_PushAndSyncFlow`, for one), so D9's condition "once no kept test replaces it" is never met.
   - The acceptance bullet still says "the code D9 lists is gone".
   - Fix: drop this item from D9. Lines "down a few" for fabriccli in the expected-direction table then need another source, or should read "level".

3. **MEDIUM, D11: some deletions in D3 belong to no part.**
   - L1 is limited to "the narrow Finalize tests they replace". The Finalize tests that go unreplaced or are only trimmed are named in no part: merge/mark/push order, message composition, `TestFinalize_StuckReasons`, `TestFinalize_OwnerChecks`, `TestFinalize_LandCheck`, autorun, landing record, pre-merge, commit status.
   - Run L1 to L5 as written and those files keep their lines, so the package misses D3's end state.
   - Fix: give L1 "every other `finalize_*` test not in L2 to L5", plus the pre-merge and commit-status tests.
   - C1 to C3 have the same gap for housekeeping, origin judge, ended run, records layout and warp binding.

4. **MEDIUM, D9 and G1: the dead `Push` is the setup helper of kept tests.**
   - Ten gitrepo test files call `Push(RefNamespace{})`, among them the lock, fetch, replay, merge and delete-remote-branch tests. Many are fixtures for rows D8 keeps.
   - G1 deletes `Push`, so none of those files compile until each call is changed. G1 is therefore not limited to "dead push code and its tests", and it edits files G2 and G3 own. Order holds, since both come after G1.
   - Fix: say in D9 or G1 that fixtures switch to `PushRebaseFree` or a plain git push. Note too that `TestPush`, the push flow's base, loses its `Push` steps in G1.

5. **LOW, D3 step 5: the leftovers case does not run on the shared hub as it stands.**
   - The old test commits `proj` before it adds the task and parent pairs, so both hold it. In `TestFinalize_OverRealHub`, pairs are added from the hub with no `proj`.
   - Fix: say the tracked directory is committed before the first pair is added.

6. **LOW, D3 step 4: the flow unsets the parent's upstream once at its top, so "ahead" and "diverged" need it set again.**
   - Those states persist on the shared parent and would stop every later landing step.
   - Fix: say step 4 restores the upstream and runs last, or undoes its state.

7. **LOW, D3 step 1: "fixer turns already spent" is not what decides a plain failing command's stop.**
   - `gateStop` runs before the spent check, and a gate failure that shows no failed run can halt there. Nothing lands either way, so the purpose is met.
   - To reach the spent halt, the command must print a failed-tier summary, as `failingGate` in `internal/loomcli` does.
   - `newFinalizeAt` leaves the attempt cap at 0, so no attempt record is needed.

**Decisions walked**

| Decision | Case | Purpose met |
|---|---|---|
| D1 | L5 moves one rule; other parts move none | yes |
| D2 | `TestFinalize_RecordsWhetherTheLandedDiffIsEmpty` guards no listed risk, so it goes | yes |
| D3 | steps 1 to 5 on the real hub | steps 1, 2 yes; 3 no (finding 1); 4, 5 with setup unstated |
| D4 | landed pair through `TestRun_RemovalsEndTheSessionAndRemoveThePair`; draft claim through `settleClaim` | yes |
| D5 | add with `--parent`, adopt, push, sync on one hub | yes |
| D6 | one production line changes, no test file does | yes |
| D7 | `TestMergeLifecycleFlows`: same snapshots in flow and verdict rows fold into one | yes |
| D8 | stale lease row folded into the push flow | yes, after finding 4 |
| D9 | `Push`, `queueUpkeepOrder`, `pairRemover`, `spawnPairPush` | last one no (finding 2) |
| D10 | `beam.account` on a beam landing is dropped, on a task landing named | yes |
| D11 | G1 then G2 and G3; L1 then L2 to L5 | order yes; coverage no (finding 3) |
| D12 | whole-package `--no-carry` tier1 run, then the report row | yes |

**Tool calls**

- Spent-attempt code and `newTestDeps`: needed to run D3 step 1; context held only the callers.
- `internal/fabriccli/export_test.go` and `internal/pairteardown/removal.go`: needed to run D9; context held only grep lines.
- gitrepo retry and push tests, and the pairteardown removal flow: needed for D8, D9 and D4; context held no bodies.
- fabriccli `TestMain`, the add verb, `gateAndFix`, and the list of tests calling `Push`: needed to confirm findings 2, 4 and 7.
