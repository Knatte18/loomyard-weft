```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I took one concrete case through each decision's mechanism and checked its end state against the decision's stated purpose.

**Walkthrough list**
- D1, Bolt `main` only: met. The board branch has 0 merges, and its first-parent count equals its full count (45,588).
- D2, first run on 2026-12-11 (cutoff 12-04) gives a baseline; on 12-12 the not-yet-folded commits before cutoff 12-05 fold into the 12-04 group: met. The baseline, which has no parent, keeps its id, and the 12-04 group's parent is the baseline.
- D3, rebuild of the folded groups plus the re-parented week in fast-import: met. I checked it in a throwaway repo: `M 040000 &lt;tree&gt; ""` reuses the root tree as is, and two separate runs of the same stream gave the same commit id. Without an `author` line the author is the committer, so D3's "own author" needs an explicit `author` line. The plan writer will have to write it, but it is not a defect.
- D4, prime dobby on a hub with no prime owner, two machines on the same day: met. The second machine's lease is refused, and its retry finds nothing to fold.
- D5, machine A: owed push (step 1) → fetch level at T → build S → leased push → step 5 realign through D6: **not met** (finding 1).
- D6, machine B, in sync, with one unpushed commit L: fetch writes `fetch: forced-update` S; `TrackingValues` returns […, T, S]; the newest value B's head descends from is T; S has a twin of T; L is replayed: met.
- D6, absent Bolt whose local head is T (Nov 30) with the first squash a baseline: met only by inference (finding 3).
- D7, after B's realign, expiry of the reflogs of the branch, the tracking ref and the worktree HEAD: **not met** (finding 2).
- D8, the verb returns its outcome, groups and tips, and the dobby writes the line after the verb returns: met.
- D9, one board note: met.

**Findings**

1. BLOCKING, design. Location: `_lym/discussion/decision-record.md` D5 step 5 and D6's first bullet. On the machine that squashes, the last-held-tip read returns only the new tip S, so its own Bolt never realigns.
   - Step 4's `UpdateRemoteBranchLeased` calls `recordLandedPush`, which moves the tracking ref to S with `update-ref -m "update by push"` (`internal/gitrepo/push.go:429-431`, `internal/gitrepo/pushdestination.go:22`, `:147`).
   - `trackingReflog` → `fabriccore.TrackingValues` walks the reflog newest first and stops at the first push entry, so it returns `[S]` (`internal/fabriccore/rewrite.go:36-48`, `internal/fabricengine/reflog.go:12-31`).
   - The local head T does not descend from S, so step 5 finds no last-held tip. D6 then falls to "every other case keeps today's path". That path replays every "ahead" commit (the whole old chain) and otherwise ends in `BoltSkipDiverged` (`internal/fabriccore/boltpull.go:96-117`).
   - The same holds on any Bolt whose newest tracking entry is a push to the rewritten tip.
   - Fix: D6 reads the last-held tip from the reflog values before the push that moved the ref to the squashed tip, or the squash records that tracking move under a subject of its own. State which, and add a case for it to the D6 verdict table.

2. MEDIUM, design. Location: `_lym/discussion/decision-record.md` D7 and the Acceptance criterion "no old commit is reachable from any ref or reflog". The expiry leaves out `refs/remotes/origin/HEAD`'s reflog, which keeps the old commits alive.
   - In the live store that reflog holds 20,036 entries, the same count as `origin/main`, and the Constraints' own `for-each-ref --contains` lists `refs/remotes/origin/HEAD`.
   - A hermetic `git clone` creates that symref too, so the tier1 outcome fails as specified, and on real hubs D7 frees nothing.
   - Evidence: the handler's reflog count in the manifest; the Constraints at decision-record.md:190.
   - Fix: name every reflog that reaches the board history, `origin/HEAD` included.

3. LOW, consistency. Location: `_lym/discussion/decision-record.md` D6's fourth bullet. "Origin's chain has folded that tip's effective day" does not say how a `Lym-Bolt-Squash: baseline` trailer, which names no day, counts as folding a day.
   - Walk: an absent Bolt at T (Nov 30) meets the first squash, whose chain holds only a baseline and no day trailers.
   - The verdict needs a rule such as "the baseline folds every day up to its own committer day". It also needs T's effective day, which depends on the whole old first-parent chain before T (D2's raise rule), and the record names neither input for the snapshot.
   - Evidence: decision-record.md:63-65 and :146.
   - Fix: state the baseline's day coverage and where the verdict gets T's effective day.

Throwaway repository created and removed: `.scratch/gitcheck-walkthrough`.

Tool calls:
- Read `internal/gitrepo/pushdestination.go` `recordPush`/`moveTrackingRef` and `PushReflogSubject`: the manifest lacked the reflog subject a leased push writes on the tracking ref.
- Counted merges and the first-parent chain of Bolt `main`: needed to check that D2/D3's first-parent rebuild drops nothing.
- Ran a fast-import probe in `.scratch/gitcheck-walkthrough`: needed to check D3's root-tree reuse and commit id stability, which the record does not pin.
- Removed `.scratch/gitcheck-walkthrough`: cleanup.
