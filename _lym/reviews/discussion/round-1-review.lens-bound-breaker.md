```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guarantee and claim in the record about existing code. Three claims break in ways that matter: a BLOCKING failure on the squashing machine itself, a wrong gc claim, and an incomplete reflog list.

**Claims attacked**
- D6, the last-held tip read through the existing tracking-reflog read: **broken.** On the machine that pushed the squash, the read returns only the new tip, so the realign finds no last-held tip (F1).
- D5, step 5, "realigns its own Bolt through D6": **broken**, for the same cause (F1).
- D5, a local commit made between step 2 and step 5 is "no loss" because D6 replays it: **broken on the squashing machine.** The commit is kept but the Bolt ends diverged (F1).
- D5, steps 1 to 4 reach a state where the local and origin board branches name the same commit: **broken on a busy multi-machine hub** (F4).
- D5, the lease bounds the force-push to the tip it read, and other refusals come back with git's message: **held.** `UpdateRemoteBranchLeased` returns `ErrLeaseRejected` bare and wraps any other error (`internal/gitrepo/push.go:418-445`).
- D5, steps 1 to 4 hold no board write lock or push lock: **held.**
- D3, "No rebase runs, so no conflict can arise": **held.**
- D3, the checks before the push make the rewrite lossless for each kept day's end state: **broken.** The checks never look at the folded commits (F5).
- D2, the folded prefix keeps its commit ids from one squash to the next: **broken when two machines squash** (F6).
- D2, a second run on the same day, on any machine, rewrites nothing: **held.**
- D4, with the switch off no code path rewrites the board branch: **held.**
- D4, with no prime owner recorded the lease lets one rewrite through: **held**, apart from F6.
- D4, retries at most once an hour: **held as a bound.** On a busy hub it may never succeed (F4).
- D6, "Until then, nothing expires the reflog entry the verdict reads": **broken after 30 days** (F7).
- D6, the verdict drops no local commit, and a rollback holds no twin: **held.**
- D6, the folded-day move loses nothing local: **held.** The local head equals the last-held tip.
- D6, the three judges cover every path that meets the board's origin: **held.** Every Bolt push goes through `pushClassified`, and the replays in pull, merge and takeover act on records worktrees, not the Bolt.
- D7 and D1, the reflog expiry frees the old history ("a rewrite frees it whole"): **broken.** The reflog of `refs/remotes/origin/HEAD` is left out (F3).
- The Constraint that a full gc moves unreachable packed objects into a cruft pack and a later full gc prunes them: **broken** by my own scratch runs (F2).
- Open risks, "origin and every new clone are rid of them at once": **broken for origin** (F8).
- Constraints, `EndedSetNext` is the one reader of the board branch's older history: **held for code that exists today.** D6's twin search becomes a second reader.
- The Constraint that a run pruned inside a folded day keeps its local pair standing, the same answer as for a run origin never held: **held as stated.**

**Findings**

- **F1 — BLOCKING, design, `decision-record.md` D6 (and D5 step 5).** The read D6 relies on cannot give the squashing machine a last-held tip.
  - `trackingReflog` passes the reflog to `fabriccore.TrackingValues`, which walks it newest first and stops at the first entry whose subject starts with `update by push` (`internal/fabriccore/rewrite.go:36-49`, `internal/fabricengine/reflog.go:15-31`).
  - D5 step 4's leased push, through `UpdateRemoteBranchLeased` and `recordLandedPush`, moves the tracking ref to the new tip with that subject (`internal/gitrepo/pushdestination.go:22`, `:146`; `internal/gitrepo/push.go:430-432`).
  - So on the squashing machine the read returns only the new tip, which the local head (the read tip) does not descend from. There is no last-held tip, the verdict falls to `BoltSkipDiverged`, and the hub's own Bolt stays diverged after every squash, along with any commit made between step 2 and step 5.
  - Fix: name a source for the last-held tip that survives a push entry, for example reading past the push entry or recording the read tip explicitly, and add the squashing machine's own realign to the tier1 flow test.

- **F2 — MEDIUM, design, Constraints line 195 and Open risks line 219.** The claim about full gc is unpinned and wrong in the common case.
  - I ran two probes in throwaway repositories with git 2.53.0 and `gc.pruneExpire=1.day.ago`, after expiring the unreachable reflog entries.
  - When the pack holding the objects was more than a day old, one full gc pruned them: `cat-file -t` failed.
  - When the pack was fresh, the first gc kept them in a cruft pack (a `.mtimes` file appeared).
  - So pruning depends on how old the pack is, not on a second gc. git-gc(1) documents `--cruft` as on by default, but the record pins neither result.
  - Fix: state the observed result with its pin and correct the Open risk.

- **F3 — MEDIUM, design, D7 (and the acceptance criterion that no old commit is reachable from any ref or reflog).** D7 expires the reflogs of the board branch, its tracking ref and the worktree HEAD, but not `refs/remotes/origin/HEAD`.
  - In the live weft store that reflog holds 20,036 entries, as many as `origin/main`'s, so it keeps the whole old history reachable and the reclaim D1 and D7 promise fails.
  - The Constraint at line 190 itself lists `refs/remotes/origin/HEAD` among the refs that reach `main`.
  - Evidence: `git -C loomyard-weft reflog show refs/remotes/origin/HEAD | wc -l` printed 20036, read in the handler's context.
  - Fix: name every reflog that reaches the board branch, or expire by reachability across all reflogs.

- **F4 — MEDIUM, design, D5 steps 1 and 2.** Step 2 fetches and goes on only when the local and origin branches name the same commit.
  - A fetch moves only the tracking ref, and the Bolt push of step 1 pulls nothing when nothing is owed (`internal/fabricengine/bolt.go:129-155`).
  - On a hub where other machines write about once a minute, the local branch usually trails origin after the fetch. Every attempt then aborts as "a Bolt that differs from origin" and retries hourly, so the squash may never run.
  - Fix: fast-forward the Bolt (a Bolt pull) before comparing, or compare after a pull.

- **F5 — MEDIUM, design, D3.** The checks compare only the tip's tree and the trees of the commits after the cutoff.
  - They do not check each folded commit's tree against its group's last commit, so a grouping bug loses a day's end state undetected, against D3's rationale (line 87).
  - They do not check the message, author or dates of the commits after the cutoff, which are the fields D6's twin match depends on. A rebuild that alters one of them sends every Bolt holding local commits to the diverged path.
  - Fix: extend the check to folded trees and to the twin fields.

- **F6 — LOW, consistency, D2 line 69 and D3 line 78.** D2 says the folded prefix keeps its commit ids from one squash to the next, but neither D2 nor D3 says where the rebuilt commits' committer name and email come from.
  - A fast-import stream must name a committer. If it takes the machine's identity, a squash from another machine (D4 lets every machine try when no prime owner is recorded) rewrites the whole folded prefix with new ids.
  - Fix: pin the committer to the source commit's, or drop the claim.

- **F7 — LOW, design, D6 line 151.** The claim "Until then, nothing expires the reflog entry the verdict reads" is false.
  - Housekeeping's full gc expires reflog entries at git's defaults (`pattern/PATTERN-fabric-boundary.md`, Store housekeeping). After the forced fetch the last-held entry is unreachable from the tracking ref's new tip, so it goes after 30 days.
  - Case: a machine on an older lym (Open risks, line 221) fetches the rewrite, keeps removing pairs, and is updated after 30 days. It has lost its last-held tip and stays diverged.
  - Fix: state this bound, or protect the entry.

- **F8 — LOW, consistency, Open risks line 220.** "origin and every new clone are rid of them at once" contradicts Scope line 40, which leaves the host's gc out of scope, and the board entry's "The remote frees space only after the host's own garbage collection."
  - Only new clones are rid of the objects at once.

Throwaway repositories created: none.

Tool calls:
1. `internal/gitrepo/pushdestination.go` 95–150, `PushReflogSubject` and `internal/fabricengine/bolt.go` 120–175: the reflog subject the tracking-ref move writes, and whether a Bolt push pulls. Neither was in the manifest.
2. A grep for every user of the replay and fast-forward actions and of `RepoBolt`: to find other entry points that move the Bolt, one hop past the three judges D6 names.
3. `internal/fabriccore/pull.go`, `mergeflow.go`, `takeover.go` and `pushside.go` 330–370: whether those replays reach the Bolt, and how the Bolt push side is judged.
4. `internal/fabriclayout/refnames.go` 55–110: where the one-repository layout's tracking ref sits, to check that it keeps a reflog.
5. A grep for the fetch refspec: same question. It was inconclusive, so no finding was raised.
