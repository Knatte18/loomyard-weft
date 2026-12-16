```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff of the `lym fabric cleanup --remote` change.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `OriginOnlyBranches` | empty tips; primary, live, local, unmanaged and empty-slug branches | correct |
| `OriginOnlyBranches` | prefix `"team/"`, branches `team/left-weft` and `other/stray-weft` | correct |
| `OriginOnlyBranches` | prefix `""` (the default), branch `team/left-weft` | **wrong, F1** |
| `readOriginOnly` | no branches; nil owner reader; `ls-remote` fails; owner read fails | correct: none listed, cause named |
| `readOriginOnly` | entry on origin's board that the local board lacks, under a beam owned elsewhere | **wrong, F3** |
| `originRunLedger` | no replayer; detached Bolt (`HEAD`); no board tip; fetch fails; undecodable bytes | correct: error |
| `originRunLedger` | board tip exists, but the ledger file is not in its tree | **wrong, F2** |
| `FabricReplay.Runs` | empty data; nil, `done` and `halted · Webster` statuses | correct |
| `readUnderLock`, origin-only | pair now live; local branch made since; origin removed; tip read fails | correct |
| `readUnderLock`, origin-only | run claimed on another machine since the listing, origin's tip unchanged | **gap, F4** |
| `CleanupOrphan`, `CleanupJob` | busy lock; lock error; live; no origin; hand-over; asked again after the hand-over | correct |
| `originOnlyMoved`, `teardownRecordsSteps` | tip equal; tip moved; branch gone before the first read; branch gone between the two reads | correct: no delete on a moved or absent tip |
| `TeardownResult` | moved branch; failed tag push | correct |
| `OwedTagPushes` with an empty `WeftTip` | the tip's own tag is already local | correct: pushed as owed, then pushed again harmlessly |
| `describeOrphan` | handed off; ran in process; remote error; neither | correct |
| `CleanupEntries`, `OriginOnlySkippedReason`, `candidates` | `RunStands`; empty error; apply and dry run | correct |
| `runCleanupWithFlags` counts | origin-only `RemoteError`; hand-off; lock error | correct, never "1 of 0" |
| `readUnlanded` | landed; nil lookup; lookup error; number found; second read after a first pass | correct |
| `checkUnlandedRemoteTip` | empty `mergedHead`; equal; different; count fails | correct: a failed count refuses |
| `remoteWarpKeptReason`, `describeRemoteCandidate`, `RemoteWarpDelete` | merged with an unlanded verdict; open and merged pull request; checked out | correct: an open pull request wins, and the delete is leased to the tip |
| `fetchMergedPR`, `mergedPRAt` | bad URL; no token; list error; nil head; fork; closed unmerged; older head; more than one page | correct: each keeps the branch |
| `mergeChangesNothing` | moved only | unchanged |

**Findings**

**F1. BLOCKING, design. `internal/fabriccore/cleanup.go:149` (`OriginOnlyBranches`)**
- **Summary:** with no branch prefix configured, the sweep can delete the origin branch of another machine's live run.
- **Why:** `SlugOfBranch("", "team/left")` takes its first branch, since every string has the empty prefix. It returns `team/left`, not `left`.
- **Trace:**
  1. `fabric.branch_prefix` is a per-machine key and defaults to empty. Machine B uses `team/`, and its run `left` has pushed `team/left-weft`.
  2. Machine A, with no prefix, derives the slug `team/left`.
  3. `running["team/left"]` is false, because the ledger holds `left`.
  4. `Owners.Effective` finds no such entry and returns `""`, so the owner does not read as elsewhere.
  5. `RunStands` is false, so the branch is listed, and `--apply` deletes it while its tip is unchanged.
- The archive tag also goes under `archive/team/left/`, not the run's slug.
- This breaks the goal's "no run another machine owns". The core test uses only the prefix `team/`.
- **Fix:** derive the slug for these branches so a `/` is always cut when the configured prefix is empty, and add that row to the core test.
- **Evidence:** `internal/fabriccore/pairbranch.go:26-30`; `internal/fabricengine/config.go:158` (`CategoryMachine`); `internal/fabricengine/template.yaml:1`; `internal/boardengine/owners.go:182-186`; `internal/fabricengine/cleanuporiginonly.go:47-53`.

**F2. MEDIUM, design. `internal/fabricengine/cleanuporiginonly.go:76`**
- **Summary:** a board tip that lacks the ledger file reads as "no run stands", so every origin-only branch is offered for deletion.
- **Why:** `blobAt` returns `nil, nil` for a path not at the revision. `Runs(nil)` then gives no runs, and `ParseOwners` of empty bytes gives no owners. No error is raised and `origin_only_skipped_reason` stays empty.
- This contradicts "A ledger or an owner it cannot read keeps every such branch".
- **Fix:** return an error naming the file when origin's board tip does not hold it.
- **Evidence:** `internal/fabricengine/replay.go:414-423`; `internal/boardengine/owners.go:95-98`; `pattern/PATTERN-fabric-boundary.md`, the added bullet.

**F3. LOW, design. `internal/fabriccli/cleanup.go:35`**
- **Summary:** the owner is read from origin's ledger, but the parent chain comes from the local board, which may lag.
- **Why:** `hubgeom.ParentOf` reads the local board when the pair has no origin record here. For an entry the local board lacks, `ParentBeam` returns `""`, so the entry reads the prime's owner instead of its beam's.
- **Case:** a member entry without a run status, under a beam owned by another machine, reads as owned here and is listed. An entry with a run status is still kept.
- **Fix:** resolve the parent from the same ledger bytes when no origin record exists, or treat an entry the local board lacks as unreadable.
- **Evidence:** `internal/hubgeom/parentof.go:81-86`; `internal/boardengine/parentbeam.go:19-22`.

**F4. LOW, design. `internal/fabricengine/cleanup.go:196` (`readUnderLock`)**
- **Summary:** the under-lock re-read checks this machine only, so a run claimed elsewhere after the listing does not stop the delete.
- **Why:** the ledger and owner are read once, before the first candidate. The re-read covers live worktrees and the local branch, and the child compares only origin's tip. A claim that has not yet moved the branch passes both. The window grows with the number of orphans swept before this one.
- The tip stays archived, so no commit is lost.
- **Fix:** read the ledger and the owner again under the lock for an origin-only branch, and keep it on a claim or a failed read.
- **Evidence:** `internal/fabricengine/cleanup.go:181-200`; `internal/fabriccore/teardownchild.go:228-230`.

**Tool calls (2 of 6)**
1. Searched for `branch_prefix` and the `SlugOfBranch` test rows. My context lacked the key's category, its default and whether an empty prefix is tested.
2. Read the rest of `internal/boardengine/runlock.go` and `ParentBeam`. My context lacked what an entry missing from the local board resolves to.

I created no throwaway repository.
