```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with one concrete case each.

**Per function or branch: the case I ran, and the result**

- **`withoutFinalizeEntered`** (`replay.go:282`): correct in every case below.
  - An ended set holding only `EndedHandedOver` returns `ended` with no seam check.
  - One slug whose pair read fails sets `Failed`, so it counts as entered, is dropped and is logged.
  - One slug with no pair and prime rows past Land counts as entered.
  - With the pair found and `askParent` set, a parent read error sets `Failed`, so the slug counts as entered. That matches the old `finalizeEnteredRead`, where an error made it entered.
  - With `askParent` set, the parent not holding the work and no prime record, the slug stays live.
  - `NarrowedSlugs` and `s.narrowed` share one sort order, so `s.narrowed[len(Narrowed)]` never goes out of range.
- **`runReplay` narrowed and result:** correct. `NarrowedSlugs` sorts and drops handed-over runs, as the old `DeleteFunc(sortedSlugs)` did. The returned `ReplayResult` keeps the old fields with the same values, and the early-error path still returns a zero outcome.
- **`runRemoteTeardown` / `noticeRemoteTeardown`:** correct.
  - A read error gives `err` wrapping `ErrArchiveFailed` and a zero teardown, as before.
  - A failed `ActionRefDelete` fills `RecordsRootError`. That runner is wrapped by `keep`, so `run.failed` is set, `out.err` is non-nil, and `out.err.Error()` is safe. A non-nil `out.err` with an empty `RecordsRootError` stays empty.
  - When no action failed, the core's `ArchiveError` is set only when `out.err` is also set, so the outcome `FailedTeardownSteps` reads matches the old one.
- **`removeWeftWorktree`** with `force=true` and `alsoDeleteBranch` false or true: correct. It returns the first error among worktree removal, branch delete and prune, as before. No caller passed `remote=true`: the add rollback and `removeSibling` both passed `false`.
- **`removeStalePair` fallback** reusing `req`: correct. `req` already had `force: true`, `dirtyScopeTracked` and the same ownership, so it is identical to the deleted `fallbackReq`.
- **`removeWarpWorktreeDir` fallback** reusing `req`: correct. It has the same fields; `slug: nil` matches the old struct's omitted field.
- **`removeRun.runners` → `keepingLastError`:** correct as checked. The old wrapper only set `r.failed` on an error, while the new one clears it on a success. The verb reads `r.failed` only after a list whose last outcome failed (`remove.go:173`), and for the `FieldLocalRefs` re-read after the commit (`remove.go:289`). A failure ends the list, so at both points `r.failed` holds the same error as before.
- **`keepingFirstError`** (add, checkout, clone): correct. The first failure is kept and later ones leave it alone. Clone still overrides `ActionHubTeardown` after wrapping, in the same order as before.
- **`stopError`:**
  - In `runMerge`, `MergeStopNoMerge` and `MergeStopNotConflicted` come only from `lifecycleVerdict` (`mergeflow.go:625` ff.), so the new arms are unreachable there.
  - In the lifecycle verbs, the guard outcome carries no `DirtyPaths`, so `withDirt` changes nothing. `MergeStopMergeInRequired` never comes from `lifecycleVerdict`.
- **`lastFailed`** (handover, merge, lifecycle, takeover): correct. An empty outcome list gives false. The takeover code indexes `n-1` only after `lastFailed` is true, so `n > 0`.
- **`messageWithTrailers` → `CommitWeftMessage(msg, sha, unborn, nil, trailers)`:**
  - Born warp: Warp-SHA, then no snapshot lines (nil tags), then the trailers. Same as before.
  - Unborn: trailers only. Same as before.
  - A read error is wrapped with the same text.
  - `HeadSHA` was `f.code.CurrentSHA()`, the same read `warpHeadSHA` makes.
- **`seedWeftArtifactExcludes` → `WithExcludeLines`:** correct. Empty content gets both lines. Content without a final newline gets one first. A line already present after trimming is skipped.
- **`readJunctionFacts`:**
  - Seed side: `j.Target` equals the old local `target`. A link that cannot be resolved reads as dangling when not strict. `DotLym` is set after the read, so the facts handed to `JudgeJunction` are unchanged.
  - Unseed side: strict mode turns a failed `PointsTo` into the same "resolve link target" error, still returned with `removed`.
- **`siblingWorktreePaths`:** correct. The fallback listing and the exclusion of its own path are the same. On a listing error, `namesWiredInSiblingWorktrees` marks every name wired and `scratchLinkedInSibling` answers true, both as before.
- **`originRecordsTip` / `OriginRunStatus` / `OriginRunRecordsFile` / `OriginCodeTip`:** correct. With no branch held, each returns its zero value with a nil error. A `RefSHA` error that is not `ErrRefNotFound` propagates. `OriginCodeTip` gets the pair branch `name` back as `branch`. The order of reads and the error texts are unchanged.
- **`originRecordRunStatus`:** correct. With `%q`, the parent fetch error text is byte-identical. The batten read passes `prime` as `location`, as before.
- **`forEachCommitBetween`:** correct. An empty range returns a non-nil empty slice, as the old `make(…, 0, 0)` did. An unresolvable `from` gives `fabricengine: commit log from X to Y: …`, the same wording.
- **`firstParentLog`:** correct. For `commitsPastUpstream` with an error, the same error text is wrapped by the caller. For `NewestLandingOf`, the trailer match runs on the same message part, with the leading newline trimmed.
- **`addLedgerCreatedStamps`:** correct.
  - `addLocalCreatedStamps` with `overwrite=false` skips a stamp already there, as before.
  - `weftEndedCandidates` and `localLedgerRuns` with `overwrite=true` start from a fresh map, as before.
  - Zero `Created` times are skipped in every case.
- **`cloneProbeDir` / `probeWeftBinding` / `probeCodeOriginRoot`:** correct. A failed clone removes the directory and returns `probe weft <url>: <cause>`; the old deferred `RemoveAll` did the same. `probeMainWeftHasPath` with `FETCH_HEAD` gives the same result. Every `wrapProbeError` cause is non-nil.
- **`readProbe`:** correct. `FreshBind` is `!BindingFound && !AnchorFound`, as before, and the field mapping matches.
- **`upstreamStateOf`:**
  - In `readLocalBranch`: `ErrNoUpstream` gives none, `ErrRefNotFound` gives pruned, any other error is wrapped with the same text, and nil gives tracked with `upstreamTip` set. Same as before.
  - In `pushJob.readSide`: another error sets `Upstream=""` and `UpstreamErr`. The old code left `Upstream` at its zero value, so this is equivalent.
- **`pushJob.originTip`:** correct. With no upstream it falls back to `refs/remotes/origin/<branch>`, as both old copies did.
- **`teardownLockOwedError` → `recordOwedRecordsPushOnBranch`:** correct. The record has the same fields (`Runs = [slug]`, `CodeWorktree`), honours `OwedUnrecorded`, and logs the same warning.
- **`acquirePushLock(LockWaitUnbounded)` in `CoalescePushBothAt`:** correct. It is the same `AcquireWriteLock` call with the same error text and `acquired=true`.
- **`fetchSHAIfMissing` / `recordsAnchorAt`:** correct. A SHA already present skips the fetch, a failed fetch is wrapped by each caller with its old text, and the anchor errors keep their old text.
- **`findAdoptLocalCheckedOut`:** correct. With nothing held it returns nil, nil. A code-side hold maps to `AdoptCheckedOut`; the old code converted the error back to the same value. A listing error propagates.
- **`inspectPair` → `PairFacts`:** correct. Every field maps one to one. A prime slug leaves `facts.Pair` at its zero value, as `pair` was before.
- **`AnchorChange`, `facts.MovesLymDir` and `facts.Rerun`:** correct. `facts.From`, `facts.To` and `facts.Slug` are set at Begin (`anchorchange.go:128`) and again on resume (`anchorchange.go:240`), in step with `c.from`, `c.to` and `pair.WorktreeName`. The `heldMoveRefusal` text is unchanged.
- **`writeStampedRecord`:** correct. The integration record still carries A, B, Kind, U and the pid/start stamp.
- **`runPull` (Bolt) and `skip`:** correct. The old `skip` always returned a nil error.
- **`PullOutcome` embedding `PullResult`:** correct. The engine copies the embedded struct and then sets `SeamWarning`. Every field it copied before is in the embedded struct.
- **`readCleanup`:** correct. With nil branches, `facts.Branches` stays nil. The `Slug` is set in place on each entry. `listWeftBranches` callers in `destroy.go` use `.Name`.
- **`integrateBuild.replay`:**
  - A marker commit returns nil and builds nothing.
  - A conflict returns `ErrIntegrateConflict`.
  - With nothing to apply it returns nil.
  - Otherwise it returns the commit's error.
  - Every error path matches the old code's.
- **`resolveMergeSources`:** correct. A warp source found on neither side gives `sourceFound` false, which `readGuards` sets as `SourceFound=false`, matching the old `len(notFound)==0`.
- **`sideNotSyncedToUpstream`** now called directly: correct. It gives the same boolean as the old `syncedToUpstreamReason` wrapper.
- **`trimNewline` → `strings.TrimRight(s, "\r\n")`:** correct. They give the same result.
- **`originRefPrefix + branch`** replacing `trackingRefOf`: correct. `originRemoteName` is `"origin"` (`destroy.go:37`), the same value as the old `originRemote`.

**Findings:** none. I found no wrong result, no swallowed or misreported error, and no inconsistent state on any failure path the diff adds or changes.

**Tool calls**
1. `grep` in `warpforward.go`, `trailer.go` and `destroy.go`: to compare `HeadSHA` with `warpHeadSHA`, check `AppendSnapshotTrailers` with nil tags, and confirm the value of `originRemoteName`. My context lacked all three definitions.
2. `sed` of `remove.go:160-190` and `remove.go:280-300`: to see where `removeRun` reads `r.failed` after the switch to `keepingLastError`. My context did not show those reads.
