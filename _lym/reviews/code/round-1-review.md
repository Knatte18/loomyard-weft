---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/battenshed/land.go#pull
    summary: "A Land row's prime pull that meets another run's landing during its parent-side merge still halts the run, since the standing merge record ends the pull with ErrMergeInProgress before the new ahead rule is reached."
    fix: "Make the Land row wait for the other landing's merge instead of halting. In internal/battenshed declare an exported sentinel error, such as ErrPrimeMerging, meaning a merge stands in the prime; battenshed imports no fabricengine, so it cannot test for the engine's type itself. In the Pull closure of landDeps in internal/battencli/land.go, wrap the error of PullPrime with that sentinel when errors.As finds a *fabricengine.ErrMergeInProgress. In landProducer.pull, on an error matching the sentinel, release the prime lock, sleep through p.waits().pause for primePollInterval, take the lock and pull again, until PrimeWaitBound is spent. A pause seen in that wait must end the row through p.pause, so pull needs a paused result as CleanPrime has. A record that outlasts the bound, such as one a dead landing left, still ends as the Stuck reason of today with a way forward. Leave the action runner as it is, since it holds the parent lock over its pull. Cover it with rows in the existing land outcome table of internal/battenshed/produceroutcomes_test.go beside the dirty-prime rows: one merge that clears within the bound and one that does not. The fixture in rig_test.go must return a sequence of pull errors for that."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/pull.go#readWarpAhead
    summary: "readWarpAhead reads the upstream again but keeps the older WarpHead, so a landing committed and pushed between the two reads makes the prime look behind and sends it to a hard reset that Expect does not guard."
    fix: "In readWarpAhead, after s.facts.WarpUpstream is read again, also read s.facts.WarpHead again with warp.CurrentSHA(), returning its error, and only then compute WarpAhead. A head read after the upstream holds every tip this checkout pushed, so the branch reads as level or ahead. Update the doc comments of readWarpAhead (it no longer needs the head read before) and of FieldWarpAhead in internal/fabriccore/pull.go to name the head as read again too. Add no test: no seam reaches this point between two reads."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/pull.go#readWarpAhead
    summary: "Reading the upstream after the reflog leaves a gap: a push record appends its reflog entry before it renames the ref, so a pull between the two still judges a rewind and can reset the prime to the older commit."
    fix: "In readWarpAhead, take warp.HoldRemoteRefs() after HeadUpstreamRef and before trackingReflog, and release it once the upstream has been read again. recordPush in internal/gitrepo/pushdestination.go moves the tracking ref under that same lock, so the two reads then see one state. The lock is not reentrant: run no fetch, pull or push while it is held, which these reads do not. Release it on every return path and join a release error to the result. Make the comment above the second read say that the lock keeps a push from moving the ref between the two reads."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/battenshed/primewaits.go#TipLanded
    summary: "A prime commit that no landing made used to be refused at the pull; it now reaches TipLanded, which waits ten minutes and then names a pusher command that never pushes such a commit."
    fix: "In the spent-bound message of TipLanded, keep the text up to and including 'mend what keeps the push from landing' and add before ', then %s' a clause for the other cause: that command pushes only recorded landings, so a commit on the prime's branch that no landing made is to be pushed or reconciled in the prime by hand. The wording 'push or reconcile' is the one syncParent in internal/landingshed/finalize.go already uses for an ahead parent. Keep the opening text and the closing 'then run' part unchanged, since two rows of internal/battenshed/produceroutcomes_test.go assert them. Unverified: whether the test behind PATTERN-refusal-way-forward scans this message for steps agents' settings deny."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/battencli/landpull_integration_test.go#TestLandDeps_PullWithAnOwedLandingPush
    summary: "The pull no longer reads the push ledger, so the rows OwedTipReadsLevel and TipNotYetRecordedReadsLevel drive the same path and the ledger set-up affects no row."
    fix: "Delete the row TipNotYetRecordedReadsLevel and the unrecorded field, delete the pushledger.Update that records the tip and the one in the cleanup that drops it, and remove the imports left unused (pushledger and time). Rename OwedTipReadsLevel to UnpushedTipReadsLevel, OriginMovedPastAnOwedTipIsDiverged to OriginMovedPastAnUnpushedTipIsDiverged and UnreachableWithThePushOwed to UnreachableWithTheTipUnpushed, and reword the landed field's comment to say it pushes the tip. The remaining unrecorded, unpushed tip is the state the bug was met in, so the row still fails on the old rule. No assertion is dropped: the deleted row asserts the same result on the same path."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/weft_verbs.go:347
    summary: "The pull help text and docs/overview.md say without exception that a branch only ahead of origin is left as it is, but one that origin rewound is refused in a task pair and may be reset in the prime."
    fix: "In internal/fabriccli/weft_verbs.go change the bullet to: A warp that is only ahead of its upstream is left as it is, unless origin rewound the branch. In docs/overview.md, the line after the pull sentence of the fabric entry, add the same exception: unless origin rewound it. Both then match the doc comment of Fabric.Pull."
---

The diff fixes the halt the board entry describes: a branch that holds all of origin's commits now ends the code side of a pull with nothing moved.
I ran the tier0 tests of `internal/fabriccore`, `internal/battencli` and `internal/fabricengine`, and three tier1 tests of the pull by name; all passed.
No finding blocks.

### [MEDIUM] A landing in the middle of its merge still halts the Land row

**Location:** `internal/battenshed/land.go`, `pull`
**Issue:** The entry expects a prime pull that meets another run's landing in progress to wait or read level, and never to halt the run.
A landing through `parentHandle.Merge` writes a merge record before the merge starts and deletes it after the conclude commit (`internal/fabriccore/mergeflow.go`, `MergeRule` and `finishAnswer`).
`Pull` reads that record first and returns `ErrMergeInProgress` (`internal/fabricengine/pull.go:221`).
`PullPrime` marks only transport errors transient, so `landProducer.pull` answers "pull failed: ..." and the row is Stuck.
The Land row holds the prime lock and Finalize the parent lock, so nothing keeps the two apart, and `CleanPrime` has already returned by then.
The window is short, and it is not the one the entry observed, so this is not blocking.
Found by reading, not reproduced.

### [LOW] The second upstream read is compared with an older head

**Location:** `internal/fabricengine/pull.go`, `readWarpAhead`
**Issue:** With the head read as L1, a landing L2 that is committed and pushed before the second read gives an upstream L2 past the stale head.
`WarpAhead` is then false and the fast-forward read true, so the pull resets to L2.
With the real head at L2 the reset moves nothing, but the pull reports an advance.
With a further landing L3 on the branch, `git reset --hard` drops it: `runResetHard` uses `Expect` only for its record and event.
The window needs a commit and a finished push between two adjacent reads.

### [LOW] A push being recorded can still read as a rewind

**Location:** `internal/fabricengine/pull.go`, `readWarpAhead`
**Issue:** `updateTrackingRefInProcess` in `internal/gitrepo/trackingwrites.go` appends the reflog entry and then renames the ref into place.
A pull that reads the reflog and the upstream between the two sees the pushed tip as an earlier value and the old commit as origin's.
That is a rewind to `ClassifyRewrite`, and the prime, whose commits the reflog reaches, is reset to the older commit.
Origin still holds the landing, so the next pull brings it back.
The old code had a wider window, and the commit message says it is closed.

### [LOW] The way forward does not settle a prime commit that is no landing

**Location:** `internal/battenshed/primewaits.go`, `TipLanded`
**Issue:** `PushPrimeTip` marks the landing entry, and the landing target pushes only to tips a landing recorded (`pattern/PATTERN-pair-remote.md`).
An operator's own commit on the prime is therefore never pushed.
The action runner, and Land with a deploy configured, wait `PrimeWaitBound` and then name `lym loom pusher --worktree . --landing --push-now`, which does not push it either.

### [LOW] Two rows of the Land pull test now drive one path

**Location:** `internal/battencli/landpull_integration_test.go`, `TestLandDeps_PullWithAnOwedLandingPush`
**Issue:** The rows differ only in whether the push ledger names the tip.
No code on the pull's path reads the ledger since `primeAheadByOwedTips` was removed, so the test suggests a distinction the code does not make.

### [NIT] Two texts leave out the rewound case

**Location:** `internal/fabriccli/weft_verbs.go:347`, and the `pull` lines of the fabric entry in `docs/overview.md`
**Issue:** A branch that origin rewound is also only ahead of origin, and it is not left as it is.
The doc comment of `Fabric.Pull` names the exception; these two do not.

## Focus verdicts

- **Callers of `Fabric.Pull`:** correct for a branch with unpushed commits of any origin, apart from the way forward in F4. A deploy and an action still wait until origin holds the prime's head.
- **Rewind detection:** not a defect. An empty reflog, or one that holds only the current value, gives no rewind, and the branch is left alone with nothing lost. A rewound prime with a commit never pushed is refused; without one it follows origin, as before the diff.
- **The second upstream read:** an upstream equal to the head ends as level. The two gaps are F2 and F3. No test reaches the second read, as the change description says.
- **A landing in progress in another state:** a standing merge record still halts the run, which is F1. Origin moved while a landing stands unpushed is a real divergence, so its refusal is right. A dirty prime stops the pull only when the code has to move.
- **`syncParent` and `parentMergeTip`:** not a defect. `syncParent` runs under the parent lock, and another landing holds that lock until it has recorded its tip. `parentMergeTip` takes the upstream tip of an ahead parent that is not owed and does not halt.
- **Statements of the old rule:** `internal/landingshed/doc.go` describes the landing's own reads and is still right, and no pattern file states the old rule. F6 covers the rest.
- **The test rows:** F5. The `Loosened-Check` line names the removed row and gives a measured cause, 2 commits ahead and 0 behind.

## Rejected

- `docs/research/hardener-works-study.md` lists "`pull` says diverged for a branch only ahead" as unfixed, so its preamble would need an update under `PATTERN-research-preamble`: the task acts on its board entry, not on that study, whose status is already `acted-on` and whose sentence speaks of what the campaign fixed.
- `readWarpAhead` writes `WarpUpstream`, a fact of another field, against `PATTERN-fabric-core`: the field's doc comment declares the second read, and each field is still read once in its phase.
- The second upstream read has no test: no seam reaches a point between the pull's reads, and the change description says so.
