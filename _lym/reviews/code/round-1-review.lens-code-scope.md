```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the goal points (code-scope lens).

**Goal points** (decision record alone; it has no `Added after Discussion` entries)
- **G1**: with `--remote`, list a weft branch on origin that has no local branch, no live pair and no run another machine owns.
- **G2**: the dry run names it. `--apply --remote` archives its tip and deletes it, leased on the observed tip.
- **G3**: a tip that is the head commit of a merged pull request counts as landed, with the tag push and the lease unchanged.
- **G3-alt**: reword the kept reason, only if G3 is not wanted.

**Changes and the goal point each traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | Reading and listing: `OriginOnlyBranches`, `readOriginOnly`, `CleanupBranchFacts.OriginTip` | G1 |
| 2 | Owner check: `SetRunOwnerReader`, `Topology.runOwner`, the wiring in `fabriccli/cleanup.go`, the ledger read at origin's board tip | G1 |
| 3 | Run-status exclusion: `LedgerRun.Running`, `FabricReplay.Runs`, `running[slug]` in `RunStands` | **none** (finding 1) |
| 4 | `origin_only_skipped_reason` and keeping every such branch on an unreadable input | forced by 2 |
| 5 | Hand-over to the child: `OriginOnlyTip`, `originOnlyMoved`, the `CleanupOrphan` branch, `CleanupJob`, the local-branch re-read under the lock | G2 |
| 6 | `origin_only`, `remote_pending`, `archive_tag` at origin's tip, the changed `attempted` count | G2, forced by 5 |
| 7 | `fetchMergedPR`, `mergedPRAt`, `MergedPRLookup`, `MergedPRs`, `MergedHead`, `readUnlanded`, the pass in `checkUnlandedRemoteTip` | G3 |
| 8 | `openPRList*` constants renamed to `prList*` | forced by 7, which shares them |
| 9 | `cleanupRemoteWarp` and its `afterEnumerate` parameter folded into `CleanupRemoteWarp` | forced by 7's signature change; production passed only nil and no test used it |
| 10 | Cleanup body moved to `fabriccli/cleanup.go`, `mergeChangesNothing` moved to `dirtiness.go`, ratchet entries updated | forced: both source files were on the shrink-only length list |
| 11 | Help text, `doc.go`, the `PATTERN-fabric-boundary.md` bullet, the dropped `battencli` comment | forced by 1, 5 and 7 |
| 12 | Archive-tag paragraph moved from the help to `doc.go` | forced by the 2000-byte cap, whose message says to move text to the package doc |
| 13 | Tests and test seams | forced by 1 to 7 |

**Goal points and the changes that build them**
- G1: 1 and 2, narrowed by 3.
- G2: 5 and 6.
- G3: 7.
- G3-alt: none, correctly, since G3 was built.

**Findings**

1. **MEDIUM, class `scope`**, `internal/fabricengine/cleanuporiginonly.go`, `branches[i].RunStands = elsewhere || running[slug]`
   - **Summary:** the sweep also leaves out a branch whose board entry has any run status, which the goal does not ask for, and the envelope never says so.
   - **Goal:** it names three conditions for listing: no local branch, no live pair and no run another machine owns. A halted or stale run this machine owns, with its pair and local branch gone, meets all three, yet the branch is not listed.
   - **Effect:** `CleanupEntries` (`internal/fabriccore/cleanup.go`, `case facts.LiveWarpBranches[warpBranch] || branch.RunStands: continue`) gives it no entry. `origin_only_skipped_reason` stays empty. The operator is back to reading `git ls-remote` by hand, which is the reported fault, for this subset.
   - **Writer's account:** `_lym/landing/summary.md` admits it: "A branch whose board entry still has a run status is kept, which the issue did not ask for." No `Pattern-Departure:` trailer or record entry licenses it. The stated reason, that the branch may be the only copy of an adopted run's records, is a sound one for not deleting.
   - **Fix:** keep the guard against deletion, but list the branch as kept with its reason, so the dry run names it as G2 asks. Otherwise get the parent's ruling on the narrower listing.

No other change lacks a trace, and no goal point is unbuilt.

**Tool calls**
- One call: grep for the help byte cap in `cmd/lym/clitree_test.go`, plus `git show 32172cfbf`. My context had neither the cap's definition nor that commit's own diff, and I needed both to judge change 12.

No throwaway repository was created.
