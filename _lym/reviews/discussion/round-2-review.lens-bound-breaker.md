```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked every bound, guard, ordering promise and claim about existing code that the record states.

**Claims attacked**
- D4: housekeeping is the one `internal/fabricengine` file that may call the new delete, and the guard criterion fails on the new token in any other file — **broken** (finding 1).
- D4: the token-scoped row leaves every other banned token scanned in `housekeeping.go` — held.
- D4: a non-atomic leased multi-ref delete gives each ref its own result, a moved or absent tag is refused as stale, and `pushBatch` reads the deleted ref's arrowless line as success — held (handler's git 2.53.0 run; `pushround.go:264-276`).
- D4: the round cap bounds one push whatever other callers queue — held, provided the round splits; queued requests stay pending until a later round answers them (`pushround.go:126-146`).
- D4: the delete runs under the round lock — held (`pushround.go:115`).
- D2: with no root owner recorded, every prime dobby may attempt, the lease stops a moved-tag delete and refusals count as refused — held.
- D2: a listed attempt ends the UTC day whatever its deletes did, including a failed by-SHA fetch — held; it is stated as the bound.
- D3: tags are listed before branches, so a teardown elsewhere is seen with its branch if that branch still stands — held; the remaining case, a branch deleted between the two listings, is the stated idle-run bound.
- D3/D5: a records branch protects its slug under any prefix — held. A suffix match only over-keeps (`SlugOfBranch` and `PairBranchNames` in `fabriccore/pairbranch.go:13-25`).
- D5: an unread origin or a store with no origin remote drops nothing — held as stated.
- D5: a successfully listed but empty origin — **broken** in a narrow case (finding 3).
- D5: the pending-teardown record is written before the child takes the job and removed only when no step failed — held (`remoteteardown.go:485`, `RunTeardownChild`).
- D5: the lock keep covers another slug's removal on this machine between its compaction and its record — held. The local tag listing supplies the slugs, so the probe always follows tag creation, and the lock is held from the hold through the record write.
- D5: the only remaining loss is a failed pending-teardown write followed by a child that dies before its tag push — **broken** (finding 2).
- D5: a machine that removes no pair runs no compaction — held (`housekeepStores` runs only from `SeamPairHandOver`, `runners.go:665-672`).
- D5 clone rule: a tag past the retention that origin lacks and no keep condition keeps counts as no work — **broken** by the same local-mode case (finding 2).
- Other archive-tag producers (`keepArchiveTag` in `destroy.go:2499`, Batten's leftover way forward in `readoptstop.go:172`, orphan cleanup in `cleanup.go:248`) — held. They run under a live pair whose origin branch stands, or they push the tag or write a record.

**Findings**

1. **BLOCKING, design** — `_lym/discussion/decision-record.md`, D4's guard sentences, its Rationale bound and the D4 guard criterion.
   - **Summary:** The guard scan returns early for any whole-file allowlisted file, so the new delete token is never checked in `destroy.go`, `boltsquash.go` or the other allowlisted files. D4 adds only a token-scoped row for `housekeeping.go`, so its stated bound and its criterion are false of the guard it describes.
   - **Counterexample:** a call to the new tag delete added in `boltsquash.go` passes `TestNoDestructiveBypass_FabricengineProductionSource` unchanged.
   - **Fix:** have D4 check the new token in every scanned file, the whole-file allowlisted ones included (for example a token list checked before `allow.Allowed`), or restate the bound and the criterion to name the allowlisted files as exempt. This may be F1 still open rather than a new finding.
   - **Evidence:** `cmd/lym/destructiveguard_test.go:205,217-219` (whole-file skip) and `:87-118` (the allowlisted files).

2. **BLOCKING, design** — `_lym/discussion/decision-record.md`, D5's Rationale ("The remaining bound…") and its clone rule.
   - **Summary:** A local-mode removal writes no pending-teardown record and pushes no tag, so the bound D5 states is not the only window. Its local archive tag can be the only copy of the run's records, and the next compaction drops it.
   - **Counterexample:** a pair whose records branch never reached origin, for example removed in local mode during an origin outage, is removed in local mode. It gets `archive/&lt;slug&gt;/&lt;tip&gt;` locally and nothing else, because local mode "skips every origin step". Its own removal keeps the tag only as the removed slug. At a later removal's compaction the tag is past the retention when the run idled that long, origin lacks it, no record or held lock exists, and origin holds no records branch, so D5 deletes it. The clone check then also counts it as no work.
   - **Fix:** either have a local-mode removal leave a pending-teardown record or another owed marker that D5 keeps, or state this loss as a bound.
   - **Evidence:**
     - `internal/fabricengine/remove.go:101,132`: local mode, an in-process hold with no hand-off.
     - `internal/fabricengine/remoteteardown.go:451-463`: an in-process hold writes a record only with `childEnds`.
     - `internal/fabriccore/removal.go:304,311`: the removal tags the tip.

3. **LOW, design** — `_lym/discussion/decision-record.md`, D5's paragraph on an unread origin.
   - **Summary:** D5 reads a successful but empty listing as origin having expired everything. With the records remote repointed to a fresh or migrated repository, every past-retention local copy whose slug has no records branch there is dropped, and that state is not stated as a bound.
   - **Fix:** state it as a bound, or drop nothing when origin lists no archive tags at all.
   - **Evidence:** `internal/fabricengine/remoteleftover.go:248-276` (an empty listing returns an empty map with no error) and `housekeeping.go:203-207` (only an error keeps every tag).

**Tool calls** (no throwaway repositories created)
1. Searched for archive-tag creators and push sites, to find producers one hop past the manifest.
2. Read `fabriccore/cleanup.go` 175-270 and `fabricengine/destroy.go` 2485-2515, to check whether the orphan-cleanup and reset-keep tag paths leave an unpushed tag with no record.
3. Read `battencli/readoptstop.go` 140-200 and the `keepArchiveTag` callers, to check the Batten leftover tag producer.
4. Searched the `holdTeardown` callers and the pending-record writers, to find teardowns that write no pending record.
5. Read `fabricengine/remove.go` 100-135, to confirm what local mode skips.
