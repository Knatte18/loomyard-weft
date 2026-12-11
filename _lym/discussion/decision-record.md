## Goal

Realign every Bolt onto a squashed board branch from its last-held tip

Takes: Nothing from another part. It hooks the three judges that meet the board branch's origin today: the Bolt pull rule (`internal/fabriccore/boltpull.go`, run from `fabricengine.Bolt.Pull`), `fabriccore.JudgeBranch` in the origin reconcile (`internal/fabricengine/originreconcile.go`), and the rejected-push retry `retryBoltPush` in `internal/fabricengine/pushclassified.go`. `cmd/lym/filelength_test.go` caps `pushclassified.go` at its current length, so the retry's new consult and the mover live in a new file of `internal/fabricengine`.
Delivers: D6 in every step but the reflog expiry after a realign: one fabriccore verdict for an origin tip that does not descend from the last-held tip, consulted by the three judges; the engine reads every value of the tracking ref's reflog through `gitrepo.Repo.Reflog` (not through `fabriccore.TrackingValues`), takes the newest value the local head descends from as the last-held tip, fills the snapshot with that tip's effective day and whether origin's chain holds its twin or has folded its day, and moves or replays under the board write lock and the push lock, judging again under them; every other case keeps today's `BoltSkipDiverged` path. Because D6 reads the last-held tip's effective day and origin's folded days by D2's rule, this part builds D2's effective-day step (a commit's UTC committer day, raised to its predecessor's effective day and capped at today, the chain read oldest first) and the read of the `Lym-Bolt-Squash: <yyyy-mm-dd>` and `Lym-Bolt-Squash: baseline` trailers, as pure fabriccore functions with their own tier0 rows; bolt-squash-daily builds the rest of D2 on them. D6's step that expires the reflog entries once a realign succeeds is built by bolt-squash-daily with D7.
Exports: The fabriccore realign verdict and its snapshot fields (all reflog values, the last-held tip, its effective day, twin and folded-day facts), called by the Bolt pull rule, `JudgeBranch` and the push retry in this part; the fabriccore effective-day and squash-trailer functions, called by this part's snapshot fill and later also by bolt-squash-daily's fold rule; a gitrepo first-parent read that returns each commit's committer date and message, called by this part's snapshot fill; the realign mover in `internal/fabricengine`, called by the three judges' paths in this part.

## Scope

The part changes these packages:

- internal/fabriccore (about 750 changed lines)
- internal/fabricengine (about 450 changed lines)
- internal/gitrepo (about 150 changed lines)

## Decisions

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - realign-no-engine-flow-test (class design, severity MEDIUM, open in rounds 1)
  - realign-unbounded-ancestry-probes (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier0 table test in `fabriccore` pins D6's verdict.
  Its rows: a squash with local commits, replayed from the twin; a squash with none and the tip's twin on origin, moved;
  a squash with none and the tip's day folded, moved; the squashing machine's own realign, its reflog values ending in its push of S;
  an ordinary divergence after an earlier squash, left to today's replay;
  a rollback to an older squashed tip, left diverged; and an absent Bolt with commits past the window, left diverged.
