```yaml
lens: existing-paths
outcome: reported
```

Task: trace the existing code that also writes or reads what each decision changes.

**Findings**

1. **BLOCKING, D9 (`spawnPairPush`) against D5. The variable cannot go while any test runs the add verb.**
   - The replacement does not sit in a narrow test. `TestMain` in `internal/fabriccli/testmain_test.go` sets it for the whole binary through `SetPairPushForTest`.
   - Its comment gives the reason: a detached push "would fork this test binary, and the tests read the pushed branches on the remote".
   - `internal/fabriccli/fabric.go` calls `spawnPairPush` on every add. D5's kept flow `TestCommand_PushAndSyncFlow` adds pairs and takes on adopting one from origin.
   - Without the variable, each add starts the test binary as a detached pusher, and the steps that read origin race it or find nothing.
   - D9's condition, "once no kept test replaces it", reads as if deleting tests could meet it. It never can.
   - Fix: drop this bullet, and drop "down a few" for fabriccli production lines.

2. **MEDIUM, D3 step 1. A plainly failing shell gate does not reach the spent-attempts path the step describes.**
   - `finalize.go` runs `gateStop` before it reads `rec.Spent`. A failed gate whose output shows no failed run halts there, with no fixer.
   - `TestFinalize_GateAndFixer` pins this: "a failing gate that shows no failed run halts with no fixer only when its call ended on its own".
   - `failingGate` in `internal/loomcli/finalize_queue_bisect_test.go` prints a `gateslot.TierSummaryLine` with a non-zero exit for this reason.
   - "Lands nothing" would still pass, but by the infrastructure halt, not the failed-test path.
   - Fix: say the gate prints a failed tier summary, so the run reaches the spent halt.

3. **MEDIUM, D2 to D8. The stand-in study's index entry is not mentioned.**
   - `PATTERN-research-preamble` has a change that acts on a listed study update its preamble and index entry.
   - `docs/research/README.md`'s entry for `no-fake-other-modules` records the earlier test cuts and which standing fakes they removed or left.
   - This cut removes fakes too, such as `recordingRemover`, and keeps `fakeSubstrates` and `recordingParentMerger`. Neither the constraints nor the acceptance criteria name the entry.
   - A search of the study for `landingshed`, `pairteardown` and `fabriccli` found no match, so its body may need no edit.

4. **LOW, D8. The fate of `TestHoldRemoteRefs_PassesTheHostWait…` is unstated.**
   - It is the only `internal/gitrepo` test that calls `gitexec.SetHostGate` and `SetHostProbe`.
   - Two allowlist entries in `cmd/lym/testonlycode_linux_test.go` justify those production functions by "internal/gitrepo's HoldRemoteRefs test".
   - If the lock flow absorbs or drops the test, both reasons go stale. The functions would then serve only `internal/gitexec`'s own tests.
   - Fix: list it as kept, or name the entries as part of G3.

5. **LOW, D4. Trimming `TestReadRun` may falsify a pattern claim even though the name stays.**
   - `PATTERN-run-fsm` says a rule is "Held by `TestAct` and `TestDerive` … and by `TestReadRun`". D4 keeps only the parked and past-the-parent-merge rows.
   - The constraint protects the name, not what the background says the test holds.
   - Fix: require that the rows kept still hold what the background credits to the test.

6. **LOW, D5. A guard list names a file this cut edits.**
   - `cmd/lym/cwdmutation_test.go` has an allowlist entry for `internal/fabriccli/cli_test.go`. The process re-exec there serves `TestCommand_CleanHubScenario`, which goes.
   - The last acceptance criterion covers names of tests and functions, not files. I did not check whether an unused entry fails that guard.

**Paths traced**

| Decision | Path | Result |
|---|---|---|
| D3 step 1 | Attempt record: with no row-entry read, `readAttempts` uses entry 0, so a seeded record is not reset | survives |
| D3 step 1 | `gateStop` ahead of the spent check | breaks, finding 2 |
| D3 step 2 | Clean check after the verify in `finalize.go` | survives |
| D3 step 3 | Second fetching tip read under the lock, as `beforeSync` uses it | survives |
| D3 step 4 | `syncParent`'s ahead and diverged stops; the flow unsets the upstream today, so the step must restore it | survives |
| D3 step 5 | Merge-in base file and resume after a stop | survives |
| D3 | Shared `newTestDeps` and its fixed task head; the leftovers test already overrides it with a real read | survives |
| D4 | `settleClaim` and its one caller | survives |
| D4 | `TestReadRun` as cited by the run-FSM background | may break, finding 5 |
| D5 | Add verb's push in the test binary | breaks, finding 1 |
| D7, D9 | `CodeHasOrigin` and `SeedDropped`: no reader outside tests | survives |
| D8, D9 | `Push` and `PushCoalesced`: no caller in other packages' tests either | survives |
| D9 | `rebaseRetryTriggers`, `HasUnpushed`, `PushLockPath`: still used by production | survives |
| D9 | `pushSleep`: set by one test; production passes nil | survives |
| D9 | `pairRemover`: one production caller, passing the topology | survives |
| D9 | `queueUpkeepOrder`: one caller, order kept by two calls | survives |
| D10 | Notice reads before and after the merge stay in `configChangeNotice` | survives |
| D12 | Cost baseline and test-count check: both only fall, and landing lowers the baseline | survives |

**Tool calls**

- Callers of the dead push in other packages' tests, guard lists naming the packages' test files, and test markers: my context had only non-test callers.
- Mentions of the push names and host-gate seams in docs, guards and packages, the lock test's helpers, and the spent check: not yet read.
- `fabriccli`'s `TestMain`, the add verb's push call and `removeThrough`'s callers: my context had only the variable's declaration.
- Finalize's gate and attempt-record path, and `newTestDeps`: needed to run D3 step 1.
- Mentions of deleted tests, and the stand-in study's index entry: my context lacked the entry's text.
