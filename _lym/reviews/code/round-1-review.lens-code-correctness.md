```yaml
lens: code-correctness
outcome: reported
```

I worked through each function and branch the diff changes with a concrete input. I found no wrong result, no swallowed or misreported error, and no state left inconsistent on a failure path. One branch now does extra reads it used to skip; I report it below at LOW.

**Per function or branch: the case I ran, and the result**

- `runBuild` timeout (`gatecore.TimedOut`): call cancelled with the cause still the timeout and exit 0 gives false, as before. Cause timeout with exit 2 gives true. Correct.
- `runBuild` outcome (`gatecore.RunOutcome`): exit 0 gives "passed", exit 3 gives "failed". Correct.
- `buildsFirst` and `buildPlan`: a guard step that opts in is not Needed. Opts in with the build done is not Runs. Opts in with the build failed is Blocked, matching the old `SharedBuild && buildFailure != ""`. Correct.
- `runCardLine` (`gatecore.CardLineExit`): "exited 0" gives 1, "exited 7" gives 7, "killed" gives 1, "" gives 0 (the caller already returned 0 before). Correct.
- `runCard` phase (`gatecore.CardLinePhase`): with slotWait the state is slots, otherwise running, and the line is kept. Correct.
- `guardScanRefusal`: tried a plain error, `GuardMisplaced` with line 0, `GuardWrongTier` with a line, and an unknown kind. Each gives the old text byte for byte: same prefix, the same `%v` message, and ":N" only when the line is non-zero. Correct.
- `cappedCall`: tried a flag-shape refusal while `CwdFrom` fails. The call stays uncapped as before. It now reads the cwd first, which is harmless. Correct.
- `frontDecision`, `callEntry` and `placeCall`:
  - `resolveHub` failing gives `CapBarHubUnresolved`.
  - Outside a hub with `ResolveWorktree` failing gives `CapBarWorktreeUnresolved`.
  - A plain worktree of a hub gets the hub location, the pool and an inherited-slot check, and is treated as in a hub.
  - A keep-warm cap of 0 with a fallback logs once and stays uncapped, as before.
  - Correct.
- `front.run` (`DecideReply`): not ended answers going; ended and abandoned answers going; ended and clean replays. A `readExit` error is still returned before the decision. Correct.
- `replay` (`DecideReplay`): a failed copy stays undelivered. Code 75 exits 1 and prints the busy line. Code 3 exits 3. Correct.
- `startOrJoin` (`ChooseRun`): not found starts fresh; found and joinable joins and renews the lease; found and not joinable supersedes, then falls through to `startRun`. `joinable` is evaluated only when the run is found. Correct.
- `endStrayLine` (`EndsStrayLine`): a test-verb run gives no kill, which is correct. A card-verify run with a live runner gives no kill. A card-verify run with a dead runner and a line file kills it. The extra reads for the test verb are the LOW finding.
- `lockKey` (`DecideLockStep`): acquired holds; not acquired with less time left than the margin answers going; otherwise retries. Correct.
- `registerRunner`: a plain worktree never reads `originSlug` and registers nothing. An in-hub call with an empty slug registers nothing. Correct.
- `awaitClaim` (`DecideClaimStep`): process file present gives seen. Absent with a dead runner gives up. Absent with the bound passed gives up. It now probes `proc.IsAlive` even when the file exists, which is harmless. Correct.
- `answerRunGoing` (`DecideGoing`):
  - A slots phase with a farm and a nil pool names the farm and reads no holders.
  - A slots phase with a pool and zero holders gives an empty, non-nil `holders` list and "held by " with nothing after it, which is the old text.
  - A running phase with a nil pool gives the plain answer.
  - The exit is always `SlotBusyExit`.
  - Correct.
- `writeLease`, `leaseLapsed`, `CallExit` (detachrun): a stored later deadline is kept; an absent lease has lapsed; a signal outranks a passed lease. Correct.
- `openGreen`: a dirty tree returns nil. A clean tree outside a hub reads no hub record. Gate "" with zero-value `Reuses` is not NoReuse. The finalize key is exact-tree only. Correct.
- `reuses` (`Reuses`): the billed tier number gives false. Correct.
- `carriesOverInert`: checked equivalence with the old guard. `HoldsTargets && (!InTier || !RanAll)` is false exactly when `!HoldsTargets || (InTier && RanAll)` holds. Correct.
- `stillOnTree`: a head read error gives false. Correct.
- `recordPass` (`EntryForPass`):
  - A NoCarry tier now skips every invocation where it used to return early. The fingerprint is computed but pure.
  - A guard step writes packages; a command without targets writes a whole entry; all targets run with nothing carried writes a whole entry.
  - A non-Go scoper skips. Listed packages check for whole only when packages were carried and the module is the tier's.
  - Correct.
- `scanGuards` (`GuardsLeftOut`, `GuardsByTier`): `guardTiers` nil and empty listed sets leave everything out. Paths are cleaned the same way. Correct.
- `withOnlyTests` (`PartitionOnlyTests`):
  - A marker naming an unknown key refuses in sorted directory order, as before.
  - On refusal it now returns the request without a partial `marked`. The caller at `run.go:144` gets the error either way.
  - A caller's filter drops `held`.
  - Correct.
- `markedScope` (`PlanMarkedScope`):
  - Nothing marked and no go.mod gives the config refusal. Nothing marked with a go.mod gives the plain refusal.
  - Targets matching nothing are refused. A manual tier not covered by a listed tier is refused, checked after narrowing as before.
  - The tier map holds both the gate's tiers and the marked tiers, so `Covers` lookups match the old ones.
  - It now stats go.mod unconditionally: one extra stat, harmless.
  - Correct.
- `narrowedLine` (`SummarizeNarrowed`): tried two targets where only the second is unmatched. The index maps back to the original, not slash-converted, target as before. Correct.
- `runTest` (`ClassifyCall`):
  - A plain worktree with no targets and a gate key on a hub with no tiers is refused as plain first, as before.
  - The same worktree with targets gets lints only.
  - `RunsLive`, `UsesGreen` and `RecordsPass` are equivalent to the old expressions.
  - Correct.
- `preTierExpiry`, `acquireSlot` and `exitAfterSignal`: a cancelled call has no expiry. A failed acquire with a cancelled call exits 1. Signal 15 gives 143. Correct.
- `skippedInside`, `runTiers` and `tierFacts`:
  - An undeclared number covers nothing, as before.
  - Converting back to `impactset.GuardTest` is possible because the two struct types are identical, so it compiles.
  - Correct.
- `goPackagesScope` (`FoldGroup`, `FoldGoScope`):
  - Two groups, the first inert and the second narrowed with an own scope: the inert line prints, then the derivation line, then the own line, in the old order.
  - The own line prints once across groups.
  - Fold: inert plus narrowed gives anyWhole, so the guard dir is `tier0.Dir` with nil guards, as before.
  - All groups narrowed gives guard dir "." and the merged guards. Merging per group and then folding gives the same union as the old nested `mergeGuards`.
  - A derive error returns before anything prints for that group, as before.
  - Correct.
- `highRiskChange` and `lowRiskChange`: no patterns skips the read of the change. A read that fails gives false. A gate key whose scope is not diff skips. The key names and lines are unchanged. Correct.
- `ownPackageTiers`, `listedPackages`, `noneScope`, `allScope`, `tier0BaseScope` and `narrowDiffOnlyTiers`:
  - Tried an inert-only group, a parent error, no parent branch, and a derivation falling back to whole.
  - Each gives the old lines and shares.
  - The `scopeShare` nil check keeps the empty share's modules nil, and a narrowed share's modules non-nil.
  - Correct.
- `diffBaseGroups` (`GroupTiersByBase`): zero tiers with the parent known gives one group with no tiers. A tier with no green ancestor and an unknown parent runs whole. The parent is read once and only when needed. The explicit-base form is unchanged. Correct.
- `readCards` and `cardMatches`: "03-slug" matches card 3 with that slug. "x" matches nothing. The refusal text matches, since `strconv.Quote` gives the same result as `%q`. Correct.
- `status.go`: a hub with no holders and no waits gives empty, non-nil lists. A wait with no host takes this machine's name. Correct.
- `finishTierRun` (`ForcedExit`): `exit` is read before the forced exit is computed only in the `resultsFileLines` check, which used the commands' own code in the old code as well. Timed out with exit 0 gives 1. Process cap with exit 3 keeps 3. Correct.
- `guardStepRun` (`GuardStepArgs`): directories "." and "a" with duplicate names give packages [".", "./a"] and a compacted `-run`. The caller's args are cloned, not aliased. Correct.

**Findings**

1. LOW · design · `internal/gatecli/detachfront.go` `endStrayLine` (diff 005, lines 461–467). When a front supersedes a run that is not card-verify, `endStrayLine` now reads the run's process record and line file and probes `/proc`. The old code returned as soon as it saw the verb was not card-verify. `readProcessRecord` (`detachrun.go:205-215`) re-reads a process file that does not decode yet up to `processReadAttempts` = 5 times, `processReadRetryPeriod` = 20 ms apart (`detachrun.go:72-73`). So superseding a test-verb run whose process file is mid-write can now sleep about 100 ms while holding the key lock, for a decision whose answer is already "no kill". The verb check should run before these reads, like the other lazy guards the change keeps. This also contradicts the change description's claim that the reads behind each decision stay as lazy as before.

No throwaway repositories created.

Tool calls:
1. `grep` of `detachrun.go`, `only.go`/`run.go` and `detachfront.go` for `processReadAttempts`/`processReadRetryPeriod`, the `withOnlyTests` caller and `runnerLive`. My context did not have the retry bounds or `runnerLive`'s body, which the `endStrayLine` case needed.
