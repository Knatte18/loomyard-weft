## Goal

Keep the history of Bolt's board branch short without anyone acting by hand.
Once a day lym folds the board branch's commits older than a week into one commit per UTC day,
and the first fold turns everything before the window into one baseline commit.
The last week keeps every commit, each with the same tree as before.
lym then publishes the rewrite to origin, and every Bolt checkout of the hub follows it.

## Scope

In:

- The board branch Bolt checks out: `main` in a two-repository hub, origin's `refs/lym/heads/main` in a one-repository hub.
- The fold rule, the tree-preserving rebuild, the leased publish, the realign of every Bolt,
  and the expiry of the reflog entries that keep the old commits alive.
- The daily trigger in the prime dobby, behind a hub-wide switch that is off by default.
- An event record line for each squash attempt whose outcome changed, per D8.
- One board note on the archive tags, per D9.

Out:

- `main-weft`, every `<slug>-weft` branch and every `archive/`, `archive-owner/` and `set-aside/` tag.
  The rewrite neither moves nor deletes them.
- A `git gc` of the squash's own: pruning stays with housekeeping's existing compaction.
- The host's garbage collection on origin, which lym cannot start.
- How `_lym/events/hub-events.jsonl` is stored or appended.
- The ended-set walk over `board.json`'s history, which stays as it is (Constraints).

## Decisions

### D1 — Squash the board branch only

The rewrite covers Bolt's board branch and nothing else in the weft repository.
Rationale: per the measurements in Constraints, the board branch's history is the largest share any branch holds,
and no ref but the board branch and its tracking refs reaches it, so a rewrite frees it whole.
`main-weft` is the fork point of every task's records branch, and the archive tags reach its old commits whatever happens to the branch.

### D2 — The fold rule

A pure rule in `fabriccore` answers, from the board branch's first-parent chain and the time now, which prefix of the chain folds and into which groups.

- The cutoff is 00:00 UTC of the day seven days before today.
- A commit's effective day is the UTC day of its committer date, raised to its predecessor's effective day and capped at today.
  The chain is read oldest first.
  So every group is a contiguous prefix of what is left,
  clock skew between machines never interleaves two days, and a commit dated in the future holds nothing back.
- Commits whose effective day lies before the cutoff fold; the rest keep full detail.
- A folded commit carries a trailer `Lym-Bolt-Squash: <yyyy-mm-dd>` naming its day, or `Lym-Bolt-Squash: baseline`.
  The rule reads that trailer to know what is already folded.
- With no folded commit in the chain yet, every commit before the cutoff becomes one baseline commit.
  Otherwise every not-yet-folded commit before the cutoff folds into one commit per day,
  so a job that missed days folds each missed day separately.
- A group's commit takes the tree of the group's last commit, and that commit's author and committer, each with name, email and date.
  Its message names the group and its commit count.
  The folded prefix is rebuilt from the same inputs each time, so it keeps its commit ids from one squash to the next.
- When no unfolded commit lies before the cutoff, the rule answers nothing to do and nothing is rewritten.

Rationale: the entry asks for one baseline, then one commit per day; the trailer makes the rule idempotent,
so a second run on the same day, on any machine, rewrites nothing.

### D3 — A tree-preserving rebuild, verified before any push

The rebuild writes new commit objects that reuse the existing trees and never touches a working tree or the index.
It writes the folded groups and then re-parents every commit after the cutoff with its own tree and message,
and its own author and committer, each with name, email and date, in order.
It writes them in one `git fast-import` stream, run through `gitrepo` like every other git call.
No rebase runs, so no conflict can arise.

Before the push, the engine checks the result against the chain it was built from:
the new tip's tree equals the read tip's tree;
each folded commit's tree equals the tree of its group's last commit in the read chain;
and the new commits after the cutoff carry the same trees, messages, authors and committers, with their dates, in the same order, as the read chain's.
A mismatch aborts the squash and pushes nothing.

Rationale: identical trees make the rewrite lossless for everything after the cutoff and for each kept day's end state.
The rebuild of a busy week takes about a second (Constraints), so it needs no hub-wide quiet point.

### D4 — The prime dobby runs it daily on the root's owner, behind `fabric.bolt_squash`

A new hub-wide bool key `fabric.bolt_squash` (new), default `false`, in `internal/fabricengine/config.go`, switches the squash on.
The prime dobby runs the job as daily work of its own, beside the cache trim in `internal/dobbyengine/cachetrim.go`.
The job keeps its own stamp in the same State record as the cache trim's, `dobbyengine.State`, one per hub on each machine.
It runs only on a machine that does not read the hub's root as owned elsewhere, through `boardengine.OwnedElsewhere`.
It skips while the hub stands paused.
The dobby calls one fabric verb, which judges and acts.

- The day counts as done once an attempt pushed a squash or found nothing to fold.
- Any other outcome, such as a lease refusal, a failed push or a Bolt that differs from origin, is tried again at a later tick of the same day, at most once an hour.

Bound: the switch is off until the operator or the hub orch turns it on from the prime worktree, and the run never writes it.
With the switch off, no code path rewrites the board branch.
With it on, only a machine that does not read the root as owned elsewhere rewrites, at most once a day.
A hub with no prime owner recorded lets every machine's dobby try.
The lease of D5 then lets one rewrite through, and D2's idempotence makes the others find nothing to fold.
Rationale: a force-push of weft is data risk, and every machine of the hub must run a lym that carries D6 before the first rewrite reaches it.
Only the operator knows when that holds.

### D5 — Publish leased on the tip it read, holding no board lock across the network

The verb runs these steps:

1. It pushes any commit the board owes origin, through the existing Bolt push, which takes its own locks.
   It then runs the existing Bolt pull, `fabricengine.Bolt.Pull`, so a Bolt that only trails origin is fast-forwarded.
2. It fetches, and continues only when the local board branch and origin's board branch name the same commit, the read tip.
   A Bolt that stays diverged after the pull aborts the attempt, which D4 retries.
3. It reads the chain, asks D2's rule, builds per D3 and verifies.
4. It pushes the new tip to origin's board ref, leased on the read tip,
   through `gitrepo.Repo.UpdateRemoteBranchLeased`, which takes the namespace fabric resolves, so both layouts take the same path.
5. It realigns its own Bolt through D6, as every other machine does.

Steps 1 to 4 hold no board write lock and no push lock, so an unreachable host or a hub pause blocks no board write.
A local board commit made between step 2 and step 5 is no loss.
Either its push reaches origin first and the lease refuses the squash,
or the squash lands first and D6 replays that commit onto the new tip.

Bound: the force-push replaces origin's board branch only when origin still holds the read tip (`gitrepo.ErrLeaseRejected` otherwise),
and only with a tip whose tree equals the read tip's tree.
A lease refusal is normal when another machine wrote meanwhile: the verb returns it, and a later attempt rebuilds from the new tip.
Any other refusal, such as a protected branch, is returned with git's message.

### D6 — Every Bolt realigns onto a squash it can place

One `fabriccore` verdict judges a board branch whose origin tip does not descend from the origin tip this Bolt last held.
The three judges that meet the board branch's origin all consult it:
the Bolt pull rule in `internal/fabriccore/boltpull.go`,
`fabriccore.JudgeBranch` in the origin reconcile, for the Bolt,
and the rejected-push retry in `internal/fabricengine/pushclassified.go`.

- The last-held tip is the newest value of the tracking ref's reflog that the local head descends from.
  The engine reads every value of that reflog through `gitrepo.Repo.Reflog` and passes them all to the verdict,
  not through the existing tracking-reflog read, which keeps only the values up to the newest push entry.
  A push writes such an entry: `UpdateRemoteBranchLeased` calls `recordLandedPush`,
  which moves the tracking ref with `update-ref -m "update by push"` (`internal/gitrepo/push.go:430`, `internal/gitrepo/pushdestination.go:147`),
  and `fabriccore.TrackingValues` stops at that subject, `gitrepo.PushReflogSubject` (`internal/fabriccore/rewrite.go:43`).
  So the machine that pushed the squash S still finds the read tip T, the fetch entry before its own push of S.
- The Bolt's tracking ref keeps a reflog: the stores are non-bare clones (`gitrepo.Repo.Clone` passes no `--bare`),
  so `core.logAllRefUpdates` defaults to true.
  The live Bolt store reads `core.bare=false` and `core.logAllRefUpdates=true`,
  and `refs/remotes/origin/main`'s reflog held 20,036 entries back to 2026-11-11.
- When origin's tip descends from the last-held tip, the verdict does not apply and today's path runs unchanged.
- Origin's chain may hold the last-held tip's twin: a commit with its tree, message, author and dates.
  Then a Bolt with local commits after the last-held tip replays them onto origin's tip through the existing Bolt replayers.
  The replay takes the last-held tip as its explicit base, and its ended set covers those commits only.
- When the local head is the last-held tip, and origin's chain holds its twin or has folded its effective day, the local branch moves to origin's tip.
  A `Lym-Bolt-Squash: baseline` commit folds every effective day up to its own.
  The verdict reads the last-held tip's effective day from the chain that ends at that tip, by D2's rule,
  as a snapshot field the engine fills.
- Every other case keeps today's path, ending in `BoltSkipDiverged` with its way forward.
- The mover takes the locks the existing Bolt movers take, the board write lock and the repository's push lock, and judges again under them.
  A Bolt that another process has already realigned is then left alone.
- Once a realign succeeds, the Bolt expires its reflog entries per D7.
  Until then, the entry the verdict reads is subject to git's own expiry:
  once a fetch moves the tracking ref past it, housekeeping's gc, full or `--auto`, drops it when it is older than
  `gc.reflogExpireUnreachable`'s default of 30 days, counted from the fetch that recorded the last-held tip.
  So a Bolt whose last-held tip was fetched over 30 days before the squash reaches it may keep today's diverged path.

Bound: the verdict drops no local commit.
A rollback of origin to an older squashed tip holds no twin of a newer last-held tip, and has not folded that tip's day.
So it is not realigned and keeps today's diverged path.
A Bolt that was absent past the window and holds commits it never pushed has no twin to replay onto, and keeps today's diverged path.
A replay conflict restores the starting tip or sets a commit aside under a `set-aside/` tag, as the replay does today.

### D7 — Expire the old commits' reflog entries; leave pruning to housekeeping

Once a Bolt has realigned, `internal/fabricengine/housekeeping.go` expires the reflog entries that name the old history:
those of the board branch, its tracking ref and the Bolt worktree's HEAD, and in the two-repository layout `refs/remotes/origin/HEAD`,
each with `git reflog expire --expire=never --expire-unreachable=now`.
In that layout `refs/remotes/origin/HEAD` is a symbolic ref to the board's tracking ref, and its own reflog is empty:
in the live store `loomyard-weft/.git/logs/refs/remotes/origin/HEAD` is 0 bytes,
and with its own log empty, `git reflog show refs/remotes/origin/HEAD` falls back to `refs/remotes/origin/main`'s reflog;
that is why it printed the same 20,036 entries as `refs/remotes/origin/main`.
Its expiry stays as a guard that acts on no entry today.
A probe in a throwaway repository with git 2.53.0 showed `git reflog expire` on the symbolic ref rewriting its own log and leaving its target's untouched.
In the one-repository layout it follows the code branch and holds no board history.
It runs no `gc --prune=now`.
Housekeeping's existing compaction prunes the objects later, with its one-day prune expiry.

Bound: the expiry drops only entries their ref's current tip no longer reaches, and for HEAD only entries no ref reaches,
so the entry naming each ref's current tip stays for the next squash's D6 read,
and a local commit the replay could not place stays under its `set-aside/` tag.
The old objects leave a machine's store only at a pair removal's compaction, the one place housekeeping compacts,
so a machine that removes no pair keeps them until it does.
Rationale: housekeeping owns store gc, repack and archive-tag expiry under PATTERN-fabric-boundary.

### D8 — The dobby records each changed squash outcome in the event record

The dobby records one event record line for an attempt that reaches the fabric verb, through `internal/hubevents`, after the verb has returned,
only when its outcome differs from the previous attempt's outcome on the same day.
The dobby keeps the last outcome and its day beside the job's stamp,
in the prime dobby's State record under the prime worktree's `.lym/beam/`,
so the previous attempt is this machine's, and the day's first attempt always writes a line.
Bound: a day writes at most one line per change of outcome on each machine that tries, so a stuck prime retrying hourly writes one line for its repeated outcome, not one per attempt.
The line names the outcome (squashed, nothing to fold, lease refused, refused, failed),
the folded groups with their commit counts, and the old and new tips.
Fabric returns these as facts and imports nothing above it.
Rationale: the rewrite destroys history, so the event record keeps the one durable trace of when and what it folded.

### D9 — File a board note on the archive tags

The run files one board note, never a task.
The note says that the `archive/` tags hold 181.3 MiB of weft history that no branch reaches,
that PATTERN-pair-remote keeps every `archive/<slug>/*` tag on origin forever,
and that an expiry of those tags on origin is the larger saving.
Rationale: D1 leaves that history alone, and the figure would be lost with this record.

### Added after Discussion (parent, 2026-12-11): Operator confirms the design: squash at the first dobby action of a new day

Decision: The operator (chat, 2026-12-11) confirms D1 (the board branch only; archive tags go to a board note), D3 and D7 (fast-import rebuild with a leased push; pruning left to housekeeping) and D4 (behind the default-off fabric.bolt_squash switch). The daily squash runs at the dobby's first action on a new day, with D4's retries later that day. Q11 is closed.

Rationale: The entry asked for the operator on this data-risk design; the operator gave it in chat and named when the daily run fires.

## Constraints

- Measured on 2026-12-11 against `loomyard-weft` (git 2.53.0), by `git pack-objects --stdout --revs` piped to `wc -c`, so no file is written:
  all refs 302.8 MiB; `main`, the board branch, 104.5 MiB in 45,527 commits; `main` since 2026-12-03 plus that day's tree 23.8 MiB;
  `main-weft` 19.5 MiB; both branches' tip trees alone 0.9 MiB;
  objects only the tags reach 181.3 MiB, in 60,683 commits.
- `git for-each-ref --contains` on a `main` commit from before 2026-12-01 lists only `refs/heads/main`, `refs/remotes/origin/HEAD` and `refs/remotes/origin/main`.
  `main` shares no commit with `main-weft`.
- Rebuild speed, pinned in a throwaway repository under `.scratch/` with git 2.53.0: one fast-import stream wrote 8,000 commits reusing one tree in 0.58 s.
  A busy week on this hub holds about 8,000 to 10,000 board commits.
  The stream reuses a tree with `M 040000 <tree> ""` as each commit's only file command;
  a fast-import probe with git 2.53.0 gave the commit the named tree unchanged.
- Housekeeping runs a full `git gc` only when no other pair is live, and a geometric repack, which deletes nothing, otherwise.
  A full gc prunes an unreachable object whose pack is over a day old,
  and moves one whose pack was written within the day into a cruft pack, which a later full gc prunes.
  Pinned in a throwaway repository with git 2.53.0, where git-gc(1) documents `--cruft` as on by default:
  after `git reflog expire --expire-unreachable=now --all`, `git -c gc.pruneExpire=1.day.ago gc` pruned an unreachable commit
  whose pack was older than a day (`git cat-file -t` failed), and kept one whose pack was fresh in a cruft pack (a `.mtimes` file appeared).
- The ended-set walk, `fabriccore.EndedSetNext`, is the one reader of the board branch's older history.
  After a fold, a run created and pruned within one folded day, or pruned before the baseline, no longer shows in it.
  The walk then reads that run as not ended and keeps its local pair standing, the same answer it gives for a run origin never held.
- A `set-aside/` tag a realign's conflict writes keeps the old history reachable on that machine until the tag goes.
- The rewrite runs git only inside `internal/fabricengine`, and only through `gitrepo` and `gitexec` (PATTERN-fabric-boundary, PATTERN-gitrepo-client-boundary).
  Its rule and D6's verdict sit in `fabriccore` with no git or I/O (PATTERN-fabric-core).
  Fabric reads the board branch's origin ref through the layout's namespace and never spells `refs/lym/` (PATTERN-single-repo-hub).
- The ownership check and the event record line sit in the dobby, above fabric (PATTERN-fabric-boundary, PATTERN-hub-events).

## Auto-mode assumptions

- The board branch alone (D1).
- The switch off by default (D4).
- UTC days and a fixed seven-day window (D2).
- Space returned by housekeeping, not by a prune of the squash's own (D7).

## Open risks

- For the run's parent: the entry says a force-push of weft is data risk and needs a Discussion with the operator, and this Discussion ran autonomously.
  The record also narrows "weft" to the board branch (D1).
  The larger share, 181.3 MiB, lives in `archive/` tags that PATTERN-pair-remote keeps on origin and that D9's note carries.
  And the entry asks for a squash run by lym, never by hand, while D4 has the operator switch it on once.
  Confirm that this design, behind the default-off switch, is what the operator wants before the run goes on.
- On a hub that always has a live pair, housekeeping's full gc may not run for days,
  and a machine that removes no pair never runs housekeeping's compaction (D7).
  The objects go at the first full gc once the pack that holds them is over a day old.
  The local pack keeps the old objects until then,
  though every new clone is rid of them at once, and origin keeps them until the host's own garbage collection.
- A machine still on a lym without D6 meets the rewritten branch as a plain divergence and skips its Bolt pull until it is updated.
  D4's switch is the guard, and only the operator can say when every machine is updated.

## Acceptance criteria

- A tier0 table test in `fabriccore` pins D2's rule.
  Its rows: first run to a baseline, a later run to one commit per day, missed days folding separately,
  a commit dated before its predecessor and one dated in the future, and nothing to fold inside the window.
- A tier0 table test in `fabriccore` pins D6's verdict.
  Its rows: a squash with local commits, replayed from the twin; a squash with none and the tip's twin on origin, moved;
  a squash with none and the tip's day folded, moved; the squashing machine's own realign, its reflog values ending in its push of S;
  an ordinary divergence after an earlier squash, left to today's replay;
  a rollback to an older squashed tip, left diverged; and an absent Bolt with commits past the window, left diverged.
- A tier1 flow test in `fabricengine` drives D1, D3, D5, D6 and D7 against a hermetic origin with two Bolt clones,
  in the two-repository and the one-repository layout.
  Commits are dated across more than eight days.
  The test checks these outcomes:
  - The first clone's squash leaves origin with a baseline, a commit per folded day,
    and every commit after the cutoff with its tree unchanged and in order.
  - The first clone ends level with origin's new tip.
  - The second clone holds one unpushed board commit, meets the rewrite through the origin reconcile,
    and realigns with that commit replayed on the new tip.
  - After the reflog expiry, no old commit is reachable from any ref or reflog of either clone.
  - Origin moved between the read and the push is refused by the lease and left untouched.
- A tier0 test in `internal/dobbyengine` pins D4 and D8,
  driving the job through the dobby's `Deps` seams, as the existing cache-trim tests there do at tier0:
  a new `Deps` field for the fabric verb and the existing `Deps.RecordEvents` for the event write, both stood in.
  The job runs only with `fabric.bolt_squash` on, only where the root is not owned elsewhere, and not while the hub is paused.
  A pushed squash or nothing to fold ends the day, and a lease refusal is tried again within it.
  An attempt that reaches the verb leaves one event record line naming its outcome when that outcome differs from the previous attempt's on the same day,
  and none when it repeats.
- Review: the run filed one board note, not a task, carrying D9's figure and naming PATTERN-pair-remote's archive-tag rule.
- Review: `PATTERN.md` and the background files carry the `## PATTERN changes` below,
  and the `fabric.bolt_squash` key's template comment says it rewrites the board branch's history and that the operator turns it on.

## PATTERN changes

- `PATTERN-fabric-boundary` — changes: Running git on warp or weft: only `internal/fabricengine`, in-process; destroying only in its `destroy.go`, hub writes via a hub `os.Root`, store gc, repack, reflog and archive-tag expiry only in `housekeeping.go`, the board branch's history rewrite only in `boltsquash.go`.
- `PATTERN-bolt-squash` — adds: Rewriting Bolt's board branch: only fabric's daily squash, where the root is not owned elsewhere and the squash switch is on; trees kept and checked, pushed leased on the tip it read; a Bolt realigns onto a rewrite only from its last-held tip's twin or a folded day. (test)

## Notes for the plan writer

- D5 step 4's leased push is the existing `gitrepo.Repo.UpdateRemoteBranchLeased` in `internal/gitrepo/push.go`, which takes the `RefNamespace`.
