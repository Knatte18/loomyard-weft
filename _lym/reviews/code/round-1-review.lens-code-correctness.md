```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function, branch and error path the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and the verdict**

- `fabriccore.TrailerValue` replacing the engine's `trailerValue`: a message with two trailer lines, the second blank, then one with no trailer. Same result as before: the last non-empty value, or `""`. Correct.
- `treeAnchor`:
  - A blank marker `" \n"`: `committedMarker` trims it to `""`, `BlankMarker` is true, so the tree is listed. Correct.
  - Marker `"../out"`: `MarkerErr` is set and wrapped as "is unusable", as before. Correct.
  - An `ls-tree` failure gives the same wrap as before. Correct.
  - Applying `FromSlash` to the validated anchor is a no-op, since `ValidateAnchorRel` already returns OS form. Correct.
- `refuseEmptyOwnMarker`: an empty marker file and an unreadable one. Same as before. Correct.
- `BeamLineCommits` / `BeamCommitsPast`: an empty parent branch; a head not on the line; a merge whose ancestry check fails. The error is returned unchanged. Correct.
- `judgeWrittenPaths` / `CommitWritten` / `PullThenCommitWritten`:
  - Path cases: `nil` paths, a path missing on disk with an unborn HEAD, and an `Lstat` permission error (still counted on disk, as before). Correct.
  - A `FileAtRevision` error on the second path now returns before any `file_written` entry; this is the documented behaviour change. Correct.
- `refuseUncheckedOutWarpClone`:
  - A born HEAD returns nil without listing branches. Correct.
  - An unborn HEAD whose list fails gives nil branches, so no refusal. Correct.
  - An unborn HEAD with `"origin/main\n"` is refused with the same text. Correct.
- `readArgs` (clone directory): a stat error leaves `info` nil, and the short-circuit guards it. A file is refused, a directory passes. Correct.
- `DeriveWarpName`: `""`, `":"` and `"C:\\x\\repo\\"`. Same as before. Correct.
- `HubRepoURL`: a found binding skips the origin read; no binding plus an origin error wraps it. Correct.
- `resolveEffectiveWarpURL`: an unbound weft maps to `ErrNoWarpBinding`, a mismatch to `ErrWarpBindingMismatch`, and `effective` is `""` on both. Correct.
- `codetipsettle.readTransitions`, `lastTransitionCommit`, `unpushedTransitionSlugs`: a commit with no trailer gives `""`, as before. Correct.
- `Fabric.commit` guard: with a record present, the probes are not read (as before). With no record, a probe error is returned and present probes refuse. Correct.
- `destroy.DropLocal`:
  - A prime, another slug or a detached pair is skipped before any git read.
  - A `CurrentSHA` or `CommitsNotIn` error is returned.
  - Zero local-only commits means skip.
  - `tip` and `localOnly` are captured for the plan.
  
  Correct.
- `moveRemoteTaskBranch`:
  - `SkipPush` skips the read. Correct.
  - A `RemoteOnlyCommits` error keeps its wrap. Correct.
  - Tip `""` skips before the branch read, as before. Correct.
  - A `CurrentBranch` error is returned. Correct.
  - Origin-only commits refuse, with `branch` set. Correct.
  - An empty `PastTip` skips; otherwise the lease is on `facts.OriginTip`. Correct.
- `RestoreDetached`:
  - Not detached: the marker is removed. Correct.
  - Detached with no marker, or dirty: stays. Correct.
  - Otherwise: checkout as before. Correct.
- `Healthy` and `readWarpJunctionFacts`:
  - A branch mismatch gives the same verdict. `RepoWiredNames` is now read first, but its error is only consulted after the branch check. Correct.
  - A corrupt config is a verdict, not an error. Correct.
  - Junction shapes:
    - A missing link: the `Lstat` `ENOENT` reads as missing.
    - A real directory: `IsLink` false, so "not a junction".
    - A link pointing elsewhere: the cleaned paths differ.
    - An `IsLink` error: returned as an error.
    
    All as before, apart from the extra `Clean`, which is only more lenient. Correct.
- `checkJunctionHealth`:
  - The config-error text is byte-identical: `"warp " + "junction check unavailable…"`. Correct.
  - Verdict texts keep their `"warp "` prefix. Correct.
  - A read error now reads `check warp junction: …`; this is documented. Correct.
  - An `IsLink` error used to read "warp X is not a junction" and is now the error text. Both still return false. Correct.
- `Status`: `JudgePairSync` gives the same three outcomes, and `ScanFailurePollution` the same entry. Correct.
- `PrimeCodeRefusalStands`, with no records, only an owed code record, and a refused one: **wrong on one input** (finding 1 below).
- `commitsPastUpstream` / `firstParentLog` / `landingCommitsOn` / `AheadByOnly`:
  - An untracked branch returns false.
  - No commits read as true, as before.
  - A run named twice keeps its newest commit.
  
  Correct.
- `MoveCodeTo`, with five inputs:
  - Detached: the head is not read, dirt is read, the move is refused, and the reasons are kept.
  - Attached and not at base: stays, and dirt is never read (as before).
  - A `CurrentSHA`, dirt or ancestry error is wrapped by `fail`.
  - Not descending gives the same error.
  - Otherwise it fast-forwards.
  
  Correct.
- `NewestLandingOf`: no match returns `"", false, nil`. Correct.
- `LandingCommitsBetween`: order is kept. A SHA shorter than seven characters would panic, but it did before too. Correct.
- `readCodeTipAt` and `readCodeTipFromHistory`:
  - Kept tips equal, or an origin tip that is `""` both times: kept. Correct.
  - A transition with no tip: zero reading, and the status is not read (as before). Correct.
  - A status error or a missing status record: error, or an empty machine. Correct.
  - Origin tip `""`: missing, and ancestry is not asked. Correct.
  - An ancestry error is returned. Correct.
- `waitRecordsLocks`: the rewritten condition is the boolean negation of the old one (the zero bound is covered). Correct.
- `ffWorktree`: `changed` is passed as the dirty list, with the order kept. Correct.
- `PairLastCommit`: no side gives the zero time; with two sides the newer wins. Correct.
- `Pull.firstUnreached` / `classifyRewrite` / `trackingReflog`: the same algorithm, with `IsAncestor` and `CommitsNotIn` passed as method values. An empty listing gives nil. Correct.
- `IsPushOwed`:
  - nil: false.
  - A busy lock: true.
  - `TakeoversError`: no `PushFailedError` is found, so false, as before.
  
  Correct.
- `weftLiveness` (SkipPush): returns `localExists`. Correct.
- `inspectPair`: the registration is read only when the path is present, as before. Correct.
- `PairWorktreeStands`: absent gives false; a list error gives true; otherwise the list decides. Correct.
- `presentRecordPaths`: an `Lstat` error other than "not exist" counts as absent, as before; nil when none is present. Correct.
- `listsLinkedWorktree`, `OpenParent`, `anchorJoin`, `MoveUnderAnchor` callers, `normalizeWarpURL`, `warpURLTransportIdentity`: unchanged logic. Correct.
- `Clean`: both sides clean gives `(true, "")`, and the joined text is unchanged. Correct.

**Findings**

1. **MEDIUM, design.** `internal/fabricengine/landing.go:61-74` (`PrimeCodeRefusalStands`): a code-side failed-push record of an owed class now forces the code branch to be read.
   - When that read fails, the function returns an error where it used to return `false, nil`.
   - `gitrepo.CurrentBranch` errors on a detached HEAD (`internal/gitrepo/gitrepo.go:314-316`). So a prime whose HEAD is detached, and which has only owed records (a transport or deferred failure), now fails.
   - That error reaches the landing pusher through `runpusher.TargetRefused`'s `KindLanding` case (`internal/runpusher/targetreads.go:110-111`). There the old code answered "not refused".
   - The old code read the branch only when a refused (non-owed) record existed.
   - Fix: keep only the non-owed code records before reading the branch, or return false when no non-owed record exists. That restores the old order of reads.

No other wrong results, swallowed errors or inconsistent failure states turned up in the changed code.

**Tool calls**

- One Bash call read `gitrepo.Repo.CurrentBranch` (`internal/gitrepo/gitrepo.go:308-319`) and `runpusher.TargetRefused` (`internal/runpusher/targetreads.go:95-130`). The manifest named the runpusher caller but held neither body, and I needed them to see whether the new branch read can fail on a real prime.
