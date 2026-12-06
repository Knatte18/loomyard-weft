```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each changed production function by hand, with a concrete input and a failure of each call it makes.

**Per function or branch: case run, verdict**
- `landingshed.decideQueueAction` / `actOnOutcome`
  - No entry: queueOff. Correct.
  - Found and held: queueHeld. Correct.
  - Landed with the parent holding the commit: queueHeld. Correct.
  - Landed with the commit dropped: queueLead, and the outcome is cleared. Correct.
  - Outcome failed: queueAlone. Outcome conflict: queueMergeFirst. Empty outcome: queueLead. Correct.
  - `parentHoldsWork` error: halts before the `IsAncestor` read, as at the base. Correct.
  - `IsAncestor` error: `failed`. Correct.
  - `SetOutcome` error: `failed`. Correct.
  - Base order kept: `IsAncestor` is read only for found, not held and landed. Correct.
- `leadFacts.mayLead` / `decideLead` / `leadsBatch`
  - Action queueHeld: false, and the pre-verify is not read. Correct.
  - Lead, with no fixer change: leads. Correct.
  - Alone, with no fixer change: does not lead. Correct.
  - Fixer change, `preVerifiedAtTaskHead` error: returns `false, err`. Correct.
  - Fixer change, not judged: false. Correct.
  - Fixer change, judged: clears the outcome and leads. `SetOutcome` error is wrapped. Correct.
  - `preVerifiedStands` is still read only after the cheap facts pass, as at the base. Correct.
- `chainFacts.leaderFate` / `memberFate` in `leadBatch`
  - Leader both conflicted and held: conflicted wins, as at the base. Correct.
  - Member conflicted: `SetOutcome` and left out. A `SetOutcome` error returns before `leftOut` is set, as at the base. Correct.
  - Member held: left out. `members[i].leftOut ||= leftOut` keeps an earlier mark. Correct.
- `stepAfterBisection`
  - (givenUp, end, lockFreed) = (true, *, *): give up. (false, nil, true): end with a nil end. (false, nil, false): rebuild. All match the base. Correct.
- `markRecords` in `landPrefix`
  - `RecordsHead` error: holds the entry's records. Correct.
  - `RecordsToHold` error with a partial value: holds the entry's records. Correct.
  - Success: holds the read value. Correct.
- `HeadAheadWording` / `headAheadReason`
  - Empty commit list: base text only. Correct.
  - Own commits plus an owed landing: both parts, in base order. Correct.
  - `IsAncestor` error: wrapped error and no wording. Correct.
- `runpusher.decideParentPush` / `pushParent`
  - Candidate on origin: skipped. Not carried: refusal naming a merge. Carried and unblocked: becomes the tip.
  - Landing target with an owner blocker: the older tip still pushes. A beam with an owner blocker: the whole push is held.
  - Only dropped blockers: no whole hold.
  - `OriginHolds`, `Carries("")` and `Carries(tip, b)` errors return in the same order as the base. The blockers loop runs only when carried, as at the base. Correct.
  - Small difference: the base set `elsewhere` by tip and the diff sets it per blocker. They differ only when a dropped commit equals an owned-elsewhere landing tip, which a dropped landing (removed from the landings) cannot produce. Correct.
- `parentOwnedRefusal`, `ownerBlocker`, `droppedRefusal` (now takes the step string), `settleLandingOwedElsewhere`, `dropLanding`
  - `entry.Dropped == nil` with an owner: the map is created and the hand-over is owed. Without an owner: no hand-over. Same text as the base. Correct.
- `loomcore.OldestHeldRecords` / `loomcli.oldestHeldRecords`
  - No earlier commit, or an empty one: records. Correct.
  - Not an ancestor: records. `IsAncestor` error: `records, err`, as at the base. Correct.
  - `CurrentBranch` or `Upstream` error: `"", err`, as at the base. Correct.
  - Tracked with the commit on origin: records. Tracked and not on origin: earlier. Untracked: earlier. Correct.
  - Upstream `IsAncestor` error: `records, err`, as at the base. Correct.
- `loomcore.NewestReplacedRecordCommit` (after 2f48ed762)
  - Newest naming commit not after the snapshot, while an older one is: not found, matching the base early return. Correct.
  - No naming commit: not found. Correct.
- `replacedDecisionRecord`: the success result is right, but the failure path and cost changed. Finding 1 below.
- `loomcore.PeerRecipe` / `peerRecipe`
  - Project entry with no seed: pawl. Seed with an empty recipe: tapestry. Nil peer: board recipe. `ReadSeed` error: ignored, as at the base. Correct.
- `loomcore.ProducerRow` / `recipeRow`
  - Not a run status: 0. Producer missing from the rows: 0. Nil rows: 0. First row: 1. Correct.
- `loomcore.MemberPairNames` / `memberPairs`
  - A pair that is both a member and a fork: listed once, in first-seen order as at the base. A missing worktree is still skipped. `NamedWorktree` error returned. Correct.
- `loomcore.ReceiverWorktrees` / `decisionReceivers`
  - Project record: target first, then the members. Non-project record: target only. Same output as the base.
  - The `memberPairs` error is now raised before the target's strands are read instead of after. The returned value is still nil plus the error. Correct, no finding.
- `loomcore.StoredRecordStartRefusal` / `refuseMissingStoredRecord`
  - Status file exists: passes, even when `NeedsStoredRecord` errors. Correct.
  - Status probe fails with an error other than absence: probe refusal. Correct.
  - Unknown recipe: its error. Recipe that needs no record: passes. Correct.
  - `OpenHub` error: refusal with the way forward. `DecisionRecord` error: refusal with the way forward. Record found: passes. Not found: the rendered refusal.
  - `NoRecordRefusal` is now built eagerly, but it only formats a string. `NeedsStoredRecord` is now called on a non-first start too, and its result is ignored there. Correct.
- `loomcore.DisagreeingSeedRefusal`: byte-identical format, wraps `shedrun.ErrDisagreeingSeed`, and `ParentParam` is fed from `loomshed.SeedParentParam`. Correct.

**Findings**

1. MEDIUM, design: `internal/loomcli/driftwiring.go:338-346` (`replacedDecisionRecord`). The read now runs `RecordsCommitIsAfter` for every replace commit that names the record. Only the newest one decides the result. The base stopped at that newest commit.
   - Each older commit costs one `git merge-base --is-ancestor` process, so every read gets slower as the record's replace history grows.
   - When the check fails on an older commit that cannot affect the result, the whole read fails. The base would have returned the newest commit's bytes or not-found.
   - Fix: compute after-ness only for the first naming commit. For example, stop the loop once the first naming commit is filled.
   - Evidence: `internal/loomcli/driftwiring.go:338-346`; `internal/loomcore/replacedrecord.go` (only the first naming commit counts); `internal/fabricengine/trailercommit.go:119-128` (one git spawn per call).

No other function returned a wrong result, swallowed or misreported an error, or left state inconsistent on a failure path.

I created no throwaway repositories.

Tool calls:
1. Read the current `replacedDecisionRecord`, `memberPairs` and `decisionReceivers` bodies, `fabricengine.RecordsCommitIsAfter`, and the whole `oldestHeldRecords`. My context had only diff hunks for these, not the surrounding lines and callees (the `memberPairs` skip of missing worktrees, the cost of the after-check, and the `CurrentBranch`/`Upstream` error paths).
