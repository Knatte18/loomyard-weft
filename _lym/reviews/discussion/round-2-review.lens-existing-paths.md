```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the decision record. I traced what D1 to D12 change through the code that already runs. **No findings.**

**Paths traced**

D3, landingshed:
- **Parent upstream (step 4), survives.** `parentMergeTip` and `syncParent` read it. The flow unsets it at the start, and the step undoes both states. The lock-free merge of the diverged upstream tip into the task branch is now stated in the record (lines 136-138).
- **Failing gate with fixer cap zero (step 1), survives.** `gateAndFix` reads `rec.Spent >= FinalizeFixAttempts` as spent, so it reaches `endSpent` before `runFixer`. Because the command prints a failed tier summary, the gate is not read as one with no failed run.
- **Leftovers and the merge-in base file on resume (step 5), survives.** `removeLeftovers` runs before each clean check and does nothing unless `MergeInBasePath` and `RemoveLeftovers` are set. `newFinalizeAt` sets neither today, so the step has to wire them. The narrow test it replaces covers the same path.

D4, pairteardown:
- **Run record deletion, survives.** `Run` calls `removeRecord(slug, DropRunRecord)` only after a successful removal. A cancelled record goes and a running one stays without the flag, as the flow is to assert.
- **Mark in the loop's pid file, survives.** `holdPairLoopLock` writes it on the path the flow drives.
- **Real `cancelUnderWay` reading, survives.** `registeredBattenAlive` reads it, and it feeds `driverChecksSkipped` and `settledForSessionDown`. The three kept rows cover the record states. The held-lock and undecodable rows go. Without them, a wrong reading makes the pair look alive, which is the safe side for U.
- **Run-mail dropper, survives.** No dropper is installed in the package's tests, as the record says.

D5, fabriccli:
- **Unreachable records origin, survives.** Checkout stops in `targetWeftTip`, before `runRecordsSwitch` reaches `resolveWeftBranch`. Reconcile reaches `resolveWeftBranch` through `runWeftBranchResolve`. The record's reason for keeping both steps holds.
- **`FABRIC_SKIP_PUSH` and the `_extra` pathspec rewrite, survives.** Both sit in the push flow's last group. The added steps need to run before that group, which nothing in the record prevents.
- **`spawnPairPush`, survives.** `fabric.go:548` calls it and `TestMain` replaces it; the record keeps it.

D9, production code that goes:
- **`Push`, `PushCoalesced`, `pushWithRebaseRetry`, `ErrPullRebaseFailed`, survives.** The searches show only gitrepo's own tests and docs, plus the `gitrepoboundary_test.go:41` entry D9 names. `PushRebaseFree` runs the same `pushPlainWithRetry("", "", "", ns)`, sets the upstream the same way, and suits the fixtures that only publish.
- **`PushLockPath`, `HasUnpushed`, `rebaseRetryTriggers`, survives.** Production still uses all three: `boltpushretry.go:30`, `bolt.go:429` and `originreconcilemoves.go:65`; `pushanchored.go:116` and `pushclassified.go:229`; and `mapPlainPushError`.
- **`pushSleep`, survives.** `pushPlainWithRetry` reads it at `push.go:175`, and only `pushretry_integration_test.go:113` sets it.
- **Comments in `internal/gitrepo/doc.go` (118, 148, 158, 164), survives.** They name the deleted functions, and the last acceptance criterion covers them.
- **`CodeHasOrigin`, `SeedDropped`, survives.** There is one production write each and no production read. `pairbranch_test.go:95` and `replay_test.go:243,252` compile against them and belong to C1 and C2.
- **`queueUpkeepOrder`, `pairRemover`, survives.** Each has one production use. `runQueueUpkeep` keeps the order as two calls.

D10, config notice:
- **`configChangeNotice`, survives.** It is called at `finalize.go:592` and `:642`, both through the same function. The key list built at `:913-916` depends only on `beamLanding`, so the proposed signature carries what the rule needs.
- **File-length entry for `finalize.go`, survives.** L5 lowers it, as D10 and D11 say.

D12, figures:
- **Tier meaning, survives.** The hub's config sets `LYM_TEST_TIER` to `0-1` for tier1 and `0-2` for tier2. The tier2 row therefore covers all tiers up to tier2, as the record says.
- **Row choice, survives.** The slug filter, the ban on `-run` and the match on `start` exclude other worktrees' runs and filtered runs.

**Tool calls (5)**
1. Searched for the D9 symbols across code and docs, plus the test-only-code entries. My context had only a capped caller list.
2. Read the hub's `gate.yaml` tier env, the ratchet's covering tiers, `configChangeNotice` callers and mentions of deleted tests. My context lacked the tier values and those mentions.
3. Read the env and seam setters in fabriccli's tests and the run-record and pid-mark code in pairteardown. My context had only summaries.
4. Read `push.go` and the callers of `PushLockPath` and `HasUnpushed`. The earlier output was a preview only.
5. Read `Teardown.Run`, `holdPairLoopLock` and the body of `configChangeNotice`. My context lacked those bodies.

I created no throwaway repository.
