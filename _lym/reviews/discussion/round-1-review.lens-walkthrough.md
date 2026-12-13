```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism step by step through the code it cites, from one concrete case.

**List**
- D1 (an unset key and `0`; the key placed in `ConfigSpec` as `CategoryCrossPair` beside `BoltSquashKey`, capped like `maxArchiveTagRetentionDays`): purpose met.
- D2 (retention on, root owned here, attempt lists origin and its deletes fail, retried the next UTC day, shaped like `squashBoard`/`finishBoltSquash`): purpose met as stated. The owner gate with no owner recorded belongs to bound-breaker.
- D3 (two-repository hub, prime records store, tag `archive/Y/<sha>` dated 60 days ago, origin branch of Y made on another machine with a different `fabric.branch_prefix`): purpose **not met** (F1). Second case, one tag whose commit cannot be fetched or logged, read through `RecordsArchiveTags` as Notes points: purpose **not met** (F2).
- D4 (batch of three leased deletes, one deletable, one moved, one already gone; push round → `pushBatch` → `pushedRefLines`): per-ref outcomes come out right. The deleted ref's line has no `->`, so it reads as done; stale rejects parse under `shownRef`, and the scratch experiment confirmed this. Purpose met. Wording mismatches are F4 and F5; F3 is an annotated-tag edge case.
- D5 (removal of X on machine M; X's own tag kept by the slug rule, since `housekeepStores` runs before `finishTeardownHold` writes the record; an expired copy of slug Y with no record and no origin branch dropped by `update-ref -d`): purpose met. The same prefix mismatch as F1 hits D5's branch keep (folded into F1).
- D6 (machine N with a stale expired copy of Y, running `CleanupRemoteWarp`): the sweep pushes tags only for a slug whose code branch is a candidate. Once Y's tags and records branch are gone, Y's branch is no longer fabric-managed, so nothing is pushed back. Held.

**Findings**

F1. MEDIUM · design · `_lym/discussion/decision-record.md` D3 third bullet and D5 third keep
The branch rule cannot map a records branch to its slug across machines. A records branch is named `RecordsBranchName(BranchPrefix + slug)`, and `fabric.branch_prefix` is a machine key that "can change while pairs are live". So the root machine, reading origin's branches with its own prefix through `slugOfBranch`, misses a standing branch made under another machine's or an older prefix. It then deletes that slug's tag while the branch stands, which defeats D3's stated purpose of leaving `Add`'s replace coverage untouched. A later `Add` of the slug then meets a leftover branch no tag covers and refuses. D5's keep rule has the same gap. Fix: D3 and D5 state how a branch's slug is read independently of the reading machine's prefix, for example by matching any origin records branch whose name ends in `/<slug>` or equals `<slug>`, or by keeping every tag whose slug any branch name could carry.
Evidence: `internal/fabricengine/remoteleftover.go:76`, `internal/fabricengine/pairbranch.go:23-24`, `internal/fabricengine/template.yaml:1`.

F2. MEDIUM · design · D3 second bullet and Notes for the plan writer, second bullet
The helper Notes names breaks D3's undatable-tag rule. `RecordsArchiveTags` returns an error for the whole listing when the by-SHA fetch fails or one commit cannot be logged. D3 instead says "a tag whose date cannot be read is kept". Run through that helper, one bad tag fails the whole attempt. Under D2 that attempt "stopped before its deletes", so it is retried hourly and fails every time, and no tag ever expires. Fix: D3 states that dating is per tag, so a fetch or log failure keeps only the tags it touches, and Notes stops pointing at `RecordsArchiveTags` as the reusable dating path.
Evidence: `internal/fabricengine/snapshotrecords.go:256-272`.

F3. LOW · design · D4 first sentence
The lease is set on the commit the verb read, but `remoteTagsUnder` hands back the peeled `^{}` commit for an annotated tag. Origin's ref holds the tag object, so the lease refuses every time and the tag is kept for good, counted as refused each day. lym's own archive tags are lightweight, so only a hand-made annotated tag reaches this. Fix: D4 states that the lease takes the ref's own advertised value, or that annotated tags are skipped as kept.
Evidence: `internal/fabricengine/remoteleftover.go:261-274`.

F4. LOW · consistency · D4 second sentence
D4 says the operation "runs in the repository's push round under the remote-refs lock". A push round takes its own round lock, and the existing remote deletes run outside the remote-refs lock. Also, `pushInRound` queues one refspec per call, so a batch needs its own way to queue several requests before the round runs. Fix: drop "under the remote-refs lock" and say that the batch queues one request per tag into the round.
Evidence: `internal/gitrepo/pushround.go:97-122`, `internal/gitrepo/push.go:342-343,382-383`.

F5. LOW · consistency · Acceptance criteria, D4 `gitrepo` bullet
The criterion asks for "a push of more refs than the batch count", but D4 gives the batch count to the verb ("The verb hands it the tags in batches"), and the `gitrepo` operation has none. The test's intent cannot be read as written. Fix: the `gitrepo` test pins per-ref outcomes in one multi-ref leased delete (a deleted tag, a moved tag, a tag already gone, each with its own outcome); the batch split is pinned in the fabricengine test.
Evidence: `_lym/discussion/decision-record.md` D4, the Acceptance criteria bullet; `internal/gitrepo/pushround.go:246-279`.

Throwaway repositories created: none.

Tool calls:
1. `internal/fabricengine/cleanupremotewarp.go` (lines 20–120 and its tag-push and `remoteTagRefs` greps) plus a grep for the `ActionTag` runner: to walk D6's push-back path through `CleanupRemoteWarp`, which the manifest held only by its definition line.
2. Greps for `slugOfBranch`, `pairBranchNames`, `RecordsBranchName` and `branch_prefix` in `template.yaml`: to walk how D3's branch listing maps a branch to a slug, which the manifest did not cover.
