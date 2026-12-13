## Goal

Fold the board branch's history daily from the prime dobby, verified and pushed leased

Takes: From bolt-squash-realign: the realign verdict and mover (D6), which D5 step 5 runs on the squashing machine and the flow test's second clone meets through the origin reconcile, and the fabriccore effective-day and `Lym-Bolt-Squash` trailer functions, which D2's fold rule builds on. The chat decision added after Discussion: the daily squash runs at the dobby's first action on a new day, with D4's retries later that day.
Delivers: D1: only Bolt's board branch is rewritten, through the layout's namespace. D2's remaining steps in `fabriccore`: the cutoff at 00:00 UTC seven days back, the fold of commits whose effective day lies before it, one baseline when no folded commit exists, one commit per missed day otherwise, each group's commit taking its last commit's tree, author and committer with dates and a message naming the group and its count, and nothing to do inside the window. D3: one `git fast-import` stream through `gitrepo` reusing trees, then the tip, group and post-cutoff checks, aborting on any mismatch. D5 steps 1 to 5 in a new `internal/fabricengine/boltsquash.go`, holding no board lock across the network, pushing through `gitrepo.Repo.UpdateRemoteBranchLeased` on the read tip, with `boltsquash.go` added to `cmd/lym/destructiveguard_test.go`'s allowlist since it holds that banned token. D7 and D6's last step: after a realign succeeds, `housekeeping.go` expires the reflog entries of the board branch, its tracking ref, the Bolt worktree's HEAD and, in the two-repository layout, `refs/remotes/origin/HEAD`, with `--expire=never --expire-unreachable=now`, and runs no prune. D4: the hub-wide `fabric.bolt_squash` key, default false, in `internal/fabricengine/config.go` and its `template.yaml` comment; the prime dobby's daily job beside the cache trim in `internal/dobbyengine`, with its stamp, last outcome and day in `dobbyengine.State`, run at the first action of a new UTC day and retried at most hourly that day, only where `boardengine.OwnedElsewhere` does not read the root as owned elsewhere (wired in `internal/beamcli/dobbydeps.go`), not while the hub is paused. D8: one event record line through `Deps.RecordEvents` per change of outcome on a day, with a new kind in `internal/hubevents`. D9: the run files one board note on the archive tags. The PATTERN changes in `PATTERN.md` and `pattern/`, and the stale lines of `docs/overview.md` and the packages' doc.go files on dobby daily work and housekeeping.
Exports: The fabriccore fold rule and its group answer, called by the squash verb in this part; gitrepo's fast-import stream writer, reflog expiry and full commit identity read, called by `boltsquash.go` and `housekeeping.go` in this part; the fabricengine squash verb and its result facts (outcome, folded groups with commit counts, old and new tips), called by the dobby's job through a new `dobbyengine.Deps` field that `internal/beamcli/dobbydeps.go` wires in this part; the `fabric.bolt_squash` key, read by the beamcli wiring in this part; the new hubevents kind, written by the dobby's job in this part.

## Scope

The part changes these packages:

- internal/fabriccore (about 380 changed lines)
- internal/gitrepo (about 260 changed lines)
- internal/fabricengine (about 900 changed lines)
- cmd/lym (about 5 changed lines)
- internal/dobbyengine (about 400 changed lines)
- internal/beamcli (about 50 changed lines)
- internal/hubevents (about 10 changed lines)
- pattern (about 40 changed lines)
- . (about 4 changed lines)
- docs (about 10 changed lines)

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - squash-drops-history-reports-read (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier0 table test in `fabriccore` pins D2's rule.
  Its rows: first run to a baseline, a later run to one commit per day, missed days folding separately,
  a commit dated before its predecessor and one dated in the future, and nothing to fold inside the window.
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

## Rulings

<!-- lym:ruling arbiter-r1-fedcc1 -->
- Ruled by arbiter on 2026-12-13, on finding F3, at round 1 at Code-Bouncer of run bolt-squash-daily: Accept that a squash removes the board history lym report reads (removed raddle stores, older done labels). The fixer states the limit in docs/overview.md's sentence on lym report raddle and in internal/reportengine/doc.go's Raddle section. Once fabric.bolt_squash has folded the days, a store added and removed within one folded group, or removed before the baseline, is no longer read, and surviving commit times move to the folded group's commit.
  Follow-up work outside the run, filed as the board note bolt-squash-dail-followup-fedcc1 (Weigh lym report's loss of folded board history before turning on fabric.bolt_squash).
<!-- /lym:ruling arbiter-r1-fedcc1 -->

<!-- lym:ruling arbiter-r1-88ef06 -->
- Ruled by arbiter on 2026-12-13, on finding F8, at round 1 at Code-Bouncer of run bolt-squash-daily: Accept the gap and keep D2's cutoff rule. When the read tip itself falls in a folded group, a board commit made before the closing pull has no twin, so the board keeps D6's ordinary handling of a diverged board, which drops no commit. The fixer records this case in the Squash doc comment in internal/fabricengine/boltsquash.go, noting it needs a board with no commit for over seven days and a board write during the attempt.
<!-- /lym:ruling arbiter-r1-88ef06 -->
