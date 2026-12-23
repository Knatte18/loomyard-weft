```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function, branch and error path the diff adds or changes, I ran a concrete input step by step.

**List: function or branch, case run, result**

`ParentUnmerged` (`deps.go`)
- Tip is an ancestor of the head: held. Correct.
- Own squash commit after an earlier merge-in: clean merge-tree, tree equals the head, held. Correct.
- Parent change the beam lacks, or a conflict: not held. Correct.
- `HoldsWork` error: returned. Correct.

`judgeParentMerged`
- No pull request recorded: old refusal. Correct.
- Merged with every commit: passes. Correct.
- GitHub down: rerun refusal. Correct.

`mergedWithEveryCommit`
- No record, a nil pull request, a missing origin fact, a nil API, a failed Status call, an open or closed state, equal head, older head with and without lacking commits, a failed `MergedLacks`: all correct.
- Merged into another base branch: **wrong** (finding 1).

`mergeWatch.merged`
- First read, cached error, stale read at exactly the interval: correct.

`askLanding`
- Already flagged, merged, not merged, `markReady` refusal: correct for one call.
- Repeated refusals: finding 3.

`beamLandReading`
- Unflagged and unmerged, read error, blockers present, review mode with a merged pull request, parent owned elsewhere: correct.

`landMergedBeam`
- Not a beam, failed head read, not landed, paused lock, head moved under the lock, re-entry after a crash before or after the record drop: correct.
- Fast-forward leaves the parent without the work: **wrong** (finding 1).

`beamOnUpstream`
- Failed record read, no record, unusable origin, GitHub failure, not merged, commits missing: correct.
- Merged into another base: **wrong** (finding 1).

`upstreamEqualsBeam`
- Nil seam, push skip, no commits, failed tips read, ahead, diverged, no upstream, failed diff, equal tree: correct.

`mergedHoldsTask`, and `recordedBeamLanding` after the refactor
- Equal head, none missing, some missing, error: correct and unchanged in behaviour.

`syncForMergedBeam`
- Owed or refused parent push, failed holds read, owned elsewhere, blockers, no parent pair, dirty or diverged parent: correct.
- Beam branch deleted on origin: **stops** (finding 2).
- Upstream fetched but still without the merge: **passes silently** (finding 1).

**Findings**

1. **BLOCKING, design**, `internal/landingshed/finalize_mergedbeam.go`, `landMergedBeam` and `syncForMergedBeam`
   - **Summary:** a merged recorded pull request is recorded as landed without any check that the parent branch received the work.
   - **Case:** the pull request was retargeted on GitHub and merged into another branch. A fetch that does not yet show the merge gives the same result.
   - **Steps:**
     - `Status` reports merged at the beam's head, so `beamOnUpstream` answers true.
     - `syncParent` finds the parent equal to or behind its upstream and returns no reason.
     - `landHeld` then runs as if the parent held the work. `ownLandingCommit` falls back to the parent's head, `settleLanding` records "no landing found", and `LandLocally` records that head.
     - `pushParent` returns Done.
   - **Consequence:** origin already holds that head, so the parent's pusher can settle the landing, and the run goes on to Beam-Down without the beam's work on the parent.
   - **Regression:** before the diff, a merged pull request still went through `parentHandle.Merge`, which would have added the missing work.
   - **Fix direction:** `Status` carries neither the base branch nor the merge commit. Read the merge commit, and require it to be an ancestor of the synced parent before `landHeld`; otherwise fall through to the ordinary landing. A plain `parentHoldsWork` re-read is not enough, since it can answer false once the parent has moved on over the same lines.
   - **Evidence:** `finalize_mergedbeam.go:80-95` and `:136-156`; `finalize.go:830-832`; `finalize_queue.go:221-245` and the fallback at the end of `ownLandingCommit`; `internal/pullrequest/client.go:49-66` and `:213-231`; `internal/runpusher/parentseams.go`, `OriginHolds`.
   - **Not traced:** I did not follow whether pair teardown has its own later guard.

2. **MEDIUM, design**, `internal/landingshed/finalize_mergedbeam.go:140-146`
   - **Summary:** a beam whose branch was deleted on GitHub after the merge does not finalize by itself.
   - **Case:** the repository deletes head branches on merge, or the operator clicks "Delete branch".
   - **Steps:**
     - The local parent is not yet fast-forwarded, so `held` is false and `ownerChecks` runs the full reconcile.
     - A branch missing on origin is judged `BranchGone`, which stops the entry. `reportVerdict` returns Stuck.
     - The way forward it names is to decide whether the run ends, with `lym fabric remove` of the pair.
   - **Limits:** the ordinary path had the same stop before the diff. The new unattended landing (goal point 2) now depends on this step.
   - **Fix direction:** let a merged pull request with every beam commit pass a gone code branch, and keep the ended and owned-elsewhere verdicts.
   - **Evidence:** `finalize_owner.go:53-76`; `stuck.go:149-159`; `internal/fabriccore/originjudge.go:132-133` and `:171-181`; `internal/fabriclayout/origintypes.go:96-102`; `internal/fabriccore/failedpush.go:107-115`.

3. **LOW, design**, `internal/beamcli/dobbybeamland.go`, `askLanding` and `beamLandReading`
   - **Summary:** the one-minute bound on GitHub reads covers only the first read.
   - **Case:** a merged beam whose `ready` sequence keeps refusing, such as one with an invalid change description.
   - **Steps:**
     - `watch.merged` answers true from its cache.
     - Every tick then runs `reviewWait`, whose `PullRequestMode` reads GitHub's rules, plus a Status call under `review`.
     - `landBeam` calls `Land` again on each tick after a refusal. `askLanding` makes a fresh Status call, and `judgeReadyLanding` fetches the parent.
   - **Consequence:** ticks can be as close as `d.probe`, whose floor is one second, so the reads exceed the "about once a minute" that `doc.go` and the change description state. A flagged beam already had part of this cost.
   - **Evidence:** `dobbybeamland.go:73-96` and `:99-122`; `internal/dobbyengine/land.go`, `landBeam`, refused step; `loop.go:23-27` and `:830-834`.

**Tool calls**
1. `pullrequest.Status` and its client, `stuck.go` verdicts, `ReadConfigChanges`: the manifest had only their callers.
2. `runpusher/parentseams.go`, `pairteardown/runread.go`, `landLocally`: what consumes the landing `landHeld` records.
3. Search for gone-branch handling: to find how a deleted beam branch is judged.
4. `fabriccore/originjudge.go`: the verdict `ownerChecks` receives.
5. Dobby wake constants and users of the parent-holds seams: the tick rate for finding 3.
6. `BranchState.Stops`, the gone-branch way forward, the rest of `runread.go`: to confirm finding 2.

I created no throwaway repository.
