# Decision record — weft-archive-tag-expiry

## Goal

Expire the records store's `archive/<slug>/*` tags on origin once they are past a hub-wide retention.
They hold 181.3 MiB of run records no branch reaches (measured 2026-12-11 against the records origin).
`PATTERN-pair-remote` today keeps every such tag on origin forever; this task changes that rule.

## Scope

In:

- A hub-wide retention for archive tags on origin, off by default.
- A daily job of the prime dobby that deletes the records store's archive tags on origin past that retention.
- A change to the local expiry, so each machine's records store drops its copies of the tags origin expired.
- The guard, PATTERN, config template and doc changes that follow.

Out:

- The code store's archive tags, on origin or locally: their rule is unchanged.
- The `archive-owner/<slug>/*` tags, which the `archive/` prefix does not match.
- Turning the retention on in this hub: the operator or the hub orch does it from the prime worktree.

## Decisions

### D1 — A hub-wide origin retention, off by default

Add the key `fabric.origin_archive_tag_retention_days`, an integer number of days, in the hub-wide (cross-pair) category beside `fabric.bolt_squash`.
The shipped default in `internal/fabricengine/template.yaml` is `0`.
Any value below 1 means off: nothing on origin expires and D5's added rule does not run.
A value above 36500 is lowered to it, as the local retention's is.
The template comment says it deletes run records on origin for good,
that `lym report` and the gate report's fixer tally no longer read a run whose tag origin expired once the reading machine holds no local copy of it,
and that it is hub-wide so no machine overrides it.
It also says a tag's age is the committer date of its run's last record commit, not when it was archived,
so a run idle past the value loses its records at the first attempt after its pair's teardown deletes its origin branch.
The run changes only the shipped template; the operator or the hub orch, working from the prime worktree, sets the hub's value.

Rationale: the deletion is irreversible and shared by every machine of the hub, so it is a hub-wide value and ships off, as `fabric.bolt_squash` did.
The existing `fabric.archive_tag_retention_days` stays a machine key for local copies only.

### D2 — The prime dobby runs the expiry once a day

The prime dobby gets a daily job modelled on its board squash in `internal/dobbyengine/boltsquash.go`:

- It is due once per UTC day, and its memory lives in a new field of the dobby's state record.
- An attempt starts only with D1's retention on, the hub's root not read as owned by another machine, and no hub pause.
- The fabric verb runs off the tick on its own goroutine, and the loop's binary check waits for an attempt in flight.
- An attempt that listed origin's tags and branches ends the UTC day, whatever its deletes' outcomes.
  An attempt that could not list them, or was stopped before its deletes by a hub pause or a shutdown, is failed and retried at most hourly that day.
  A failed by-SHA fetch after the listing is no such stop: the attempt ends the day like any listed one, its undated tags kept and counted, even when no delete ran.
- Each attempt writes one dobby log line, and an outcome that differs from the last attempt's, or falls on a new day, records one hub event of a new kind `archive-tag-expiry` through `internal/hubevents`.
  The event names how many tags were deleted, kept and refused.

Rationale: the root owner's prime dobby is the one place that runs a hub-wide daily origin rewrite today, so origin sees one deleter per hub while a root owner is recorded (`PATTERN-owner-machine`).
With none recorded, the `Owner` seam returns an empty owner, which the hub wiring reads as not owned elsewhere (`boardengine.OwnedElsewhere`),
so every machine's prime dobby may attempt;
the lease keeps two deleters from deleting a moved tag, and their refusals count as refused.

### D3 — Which origin tags the verb deletes

The fabric verb lives in `internal/fabricengine/housekeeping.go`, with its rule in `internal/fabriccore/housekeeping.go` and tested at tier 0 (`PATTERN-fabric-core`).
It reads origin through the records store's namespace, so both hub layouts run the same code (`PATTERN-single-repo-hub`).
It lists origin's archive tags first and origin's records branches after, so a teardown elsewhere that pushed a tag before the listing is seen with its branch, if that branch still stands.
A tag is deleted only when all hold:

- it is under the `archive/` prefix and its slug parses;
- the committer date of the commit it names is before now less the retention, a date exactly at the cut staying;
  an origin-only commit is fetched by SHA to read it, as `lym report` does, and a tag whose date cannot be read is kept;
  dating is per tag: a failed by-SHA fetch keeps every tag whose commit it was to bring, a failed log read keeps that tag alone, and the attempt goes on with the rest;
- the branch listing holds no records branch of its slug, so a leftover branch's covering tag stays and `Add`'s replace rule is untouched.
  A records branch protects a slug whatever prefix it was made under, since `fabric.branch_prefix` is a machine key that may change while pairs are live:
  a tag `archive/<slug>/*` is kept while origin holds any records branch whose name, its records suffix removed, ends in `<slug>`.

An origin that cannot be listed deletes nothing.
A tag's age counts from its run's last record commit, so a teardown of a pair idle past the retention, on any machine, may see its fresh tag expired at the next attempt, once its branch is gone from origin.
The first attempt on a machine whose store lacks old commits downloads them to date them; they become unreachable once deleted and go at that store's next full gc.

Rationale: the bounds keep every tag a standing origin branch or an unreadable date may still need, and delete only records whose run went quiet past the retention.
The verb takes no teardown lock: that lock is machine-local and so guards nothing on another machine, while the read order and the branch rule hold on every machine.

### D4 — Leased, batched deletes through a new gitrepo operation

`internal/gitrepo` gains a leased remote tag delete that takes the namespace and, per tag, the commit the verb read; git refuses a tag that moved since.
It runs in the repository's push round under the round lock and gives each ref its own outcome:
the operation queues one round request per tag, each with its own lease, before the round runs.
The push round sends at most a fixed count of refs in one git push, splitting a larger queue for one URL across several pushes, each ref still answered on its own;
that cap, sized so one push stays within Windows' command-line limit, is the bound, whatever other callers queue.
The verb hands the operation the tags in batches of a fixed count, which bounds how many round requests one call queues and waits on.
A refused or failed ref is kept and counted, and fails no other ref.
The destructive guard in `cmd/lym/destructiveguard_test.go` bans the new operation's call token in `internal/fabricengine`.
It gains a token-scoped exemption, a row naming one file and one banned token,
and `internal/fabricengine/housekeeping.go` is exempted from the new delete token only, every other banned token still scanned in it.
The new delete token is checked in every scanned file, the whole-file allowlisted ones included,
ahead of the allowlist's early return in `TestNoDestructiveBypass_FabricengineProductionSource`,
so housekeeping's token row is the token's only exemption;
the guard's failure on that token names a token-scoped row as the exemption to add, never a whole-file row.
Today that early return skips every banned token for each whole-file `destructiveGuardAllowlist` row, `destroy.go` and `boltsquash.go` among them.

Rationale: the lease is the same protection the local expiry and the board squash rely on.
The guard's bound: within `internal/fabricengine`, housekeeping is the one file that may call the operation, and it stays barred from every other banned token;
outside the package, `PATTERN-fabric-boundary` keeps the call out by review.

### D5 — Local copies follow origin's expiry

While D1's retention is on, the records store's daily compaction in `housekeeping.go` adds a rule beside today's:
a local archive tag past the origin retention that origin no longer holds is deleted too, by `update-ref -d` with the commit it names.
The cut is computed against the origin retention on its own, so a tag between a shorter origin retention and the local one is reached.
Such a tag is kept while any of these holds:

- its slug is the one the removal tears down;
- this machine holds a pending-teardown record for its slug, which the teardown command writes before it hands the job to its detached child and which the child removes only once no step failed;
- its slug's teardown lock is held exclusive, probed with a shared try-lock as `pendingTeardowns` in `internal/fabricengine/pendingteardown.go` does,
  and probed only when the lock file already exists, so no lock file is created for a long-gone slug;
- origin holds a records branch of its slug, matched whatever prefix it was made under, as in D3.

An origin whose archive tags or records branches cannot be listed, or a store with no origin remote, drops no tag under the added rule;
today's rule keeps every local tag on an unread origin the same way.
The selection lives in `internal/fabriccore/housekeeping.go` beside `DroppableArchiveTags`, tested at tier 0 (`PATTERN-fabric-core`).
Today's rule for both stores is unchanged.

The existing-hub check of a clone follows the same rule:
`countCommitsOriginLacks` and `tagsOriginLacksByTree` in `internal/fabricengine/clone.go` count as no work a local `archive/` tag of the records store
that is past the origin retention, that origin lacks and that no keep condition above keeps.
A retention that cannot be read reads as off there, so such tags count as work as they do today.
So a machine that has not compacted since origin's expiry gets no existing-hub refusal over discarded run records.

Rationale: without it, every machine keeps the expired records forever, because today's rule drops a local tag only while origin holds it.
The pending-teardown record keeps a tag a running or dead child is still to push, and the branch rule keeps D3's leftover coverage locally.
The lock keep covers another slug's removal on this machine, which makes its local tag and compacts at `SeamPairHandOver`
before `finishTeardownHold` writes its pending-teardown record, holding that slug's teardown lock throughout.
The remaining bound: a failed pending-teardown write, which is only logged, followed by a child that dies before its tag push,
loses that tag when origin lacks the slug's records branch.
A tag past the retention that no machine ever pushed is lost with it, which is the same loss D3 makes for a pushed one.
A machine that removes no pair runs no compaction, so its copies stay until its next removal.

### D6 — Tags pushed back after expiry are left to the next attempt

Every path that pushes a slug's local archive tags origin lacks, such as a teardown child's push of an earlier teardown's tags, `CleanupRemoteWarp` and the owed-tag push, is unchanged.
A machine whose stale copy such a path pushes back gives origin a tag past the retention, which the next daily attempt deletes again.

Rationale: those pushes protect tips before an origin branch delete, and the daily attempt bounds a pushed-back tag's life to a day.

## Constraints

- `PATTERN-fabric-boundary`: archive-tag expiry, local and on origin, stays in `internal/fabricengine/housekeeping.go`, and no git runs outside fabric.
  The entry's line stays as it is; its Store housekeeping and Destruction chokepoint backgrounds change.
- `PATTERN-pair-remote`: its Archive tags are kept rule is replaced (see PATTERN changes).
- `PATTERN-gitrepo-client-boundary`: the new delete is a `gitrepo` operation; fabric parses no git output.
- `PATTERN-config-layers` and `PATTERN-config-key-names`: the key is a named constant in `internal/fabricengine/config.go`, rendered in messages through `configengine`'s key-name helper.
- `PATTERN-hub-events`: the new event kind is recorded only through `internal/hubevents`, and a failed write fails no attempt.
- `PATTERN-file-length`: `housekeeping.go` and the `internal/dobbyengine` files stay under the cap; the job may take a file of its own.
- A lightweight tag carries no date, so a tag's age is the committer date of the commit it names; `fabriccore.ExpiredArchiveTags` already dates this way.
- Git fact, pinned by git-push(1), `--force-with-lease=<refname>:<expect>`: the lease protects any ref, a tag included, and a push of an empty source deletes it only while the remote ref is at `<expect>`.
  D4's test pins the refusal of a moved tag.
- Git fact, observed with git 2.53.0 by `git push --force-with-lease=refs/tags/archive/s/a:<A> --force-with-lease=refs/tags/archive/s/b:<A> --force-with-lease=refs/tags/archive/s/gone:<A> <origin> :refs/tags/archive/s/a :refs/tags/archive/s/b :refs/tags/archive/s/gone`,
  with b moved on origin and gone absent: exit 1, origin keeps b, and stderr reads ' - [deleted] archive/s/a', ' ! [rejected] (delete) -> archive/s/b (stale info)', ' ! [rejected] (delete) -> archive/s/gone (stale info)'.
  So the non-atomic push deletes the refs whose lease holds and refuses the moved and the absent ones,
  and the push round's `pushBatch`, which finds no line for the arrowless deleted ref, answers it as success beside the refused refs.
  D4's gitrepo test pins it.
- Git fact, pinned by git-fetch(1), Tag auto-following: a fetch without a tag refspec brings only tags pointing into the history it fetches.
  Archive tags name commits no branch reaches, so a two-repository hub's records clone does not download them;
  a one-repository hub's records store fetches `refs/lym/tags/*` and does.
  So the expiry saves origin's storage, one-repository clones and fetches, and (through D5) the local stores.
- GitHub fact, pinned by GitHub's docs page "Removing sensitive data from a repository": objects a deleted ref leaves unreachable stay in origin's storage until GitHub's own garbage collection, which lym does not schedule.
- A run leaves `lym report` and the gate report's fixer tally once origin expired its tag and this machine holds no local copy of it,
  since `RecordsArchiveTags` lists the local tags before origin's;
  a value below twelve weeks shortens `lym report`'s default window.
- `CleanupRemoteWarp` treats a branch as fabric-managed when origin holds its records branch or an archive tag, so a leftover code branch whose slug's tags expired is kept, not swept.

## Auto-mode assumptions

- D1's default off, Scope's exclusion of the code store's tags and D2's root-owner gating are auto-picks (support log Q1 to Q3).
  The saving reaches origin only once the operator or the hub orch sets a value.

## Open risks

None.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - archive-commit-fetch-unbounded-cmdline (class design, severity MEDIUM, open in rounds 1)
  - summary-door-and-blast-radius-understated (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: a tier-0 test of the key's reading pins that `0`, a negative value and an unset key read as off and a value above 36500 as 36500.
- D2: a tier-0 test of the daily job, in the shape of `TestSquashBoardDaily`, pins that an attempt starts once per UTC day with the retention on, the root owned here and no pause;
  that a failed attempt retries after an hour while a listed one ends the day, an attempt whose by-SHA fetch failed after the listing included, its undated tags counted as kept;
  that a pause, another owner or the retention off starts none; and that a changed outcome records one `archive-tag-expiry` event.
- D3: a tier-0 test of the fabriccore rule pins the selection over one table: a tag past the cut is chosen, one at the cut is kept, a tag whose slug has an origin records branch is kept,
  a tag whose slug has an origin records branch made under another prefix is kept, an undatable tag is kept, an unparsable slug is kept.
- D3, D4: one broad tier-1 fabricengine test, over both hub layouts, runs the verb against a hub whose origin holds old and young archive tags, more old tags than the verb's batch count,
  and a slug with a standing origin records branch;
  afterwards origin holds the young tags and the branch's slug's tags, and lacks only the old ones.
  The same test moves one old tag on origin between the read and the delete and finds it kept and counted as refused.
- D4: `cmd/lym/destructiveguard_test.go` fails on the new delete token in any `internal/fabricengine` file but `housekeeping.go`,
  a whole-file allowlisted file such as `internal/fabricengine/boltsquash.go` included, and on any other banned token in `housekeeping.go`.
- D4: a tier-1 `gitrepo` test pins per-ref outcomes in one leased multi-tag delete: a tag at its expected commit is deleted, a moved tag is refused and a tag already gone is refused, each answered on its own.
  It also pins that a round with more queued refs than the round's cap sends them across several pushes, each ref answered.
- D5: a tier-0 test of the fabriccore selection pins over one table: a tag past the origin cut that origin lacks is dropped;
  one at the cut, one origin holds, the removed slug's, one with a pending-teardown record, one whose slug's teardown lock is held, one whose slug has an origin records branch,
  one whose slug has an origin records branch made under another prefix, and any tag under an unread origin are kept.
- D5: a tier-1 fabricengine test of the existing-hub work count pins that a local archive tag past the origin retention that origin lacks counts as no work,
  while one a keep condition keeps, and any such tag under a retention that is off or unread, counts as work.
- D5: the broad tier-1 test's records store, after a removal's daily compaction with the retention on, has dropped its local copies of the tags origin expired,
  and keeps a local tag past the retention whose slug has a pending-teardown record.
- Review: D6 — the change leaves every push of tags origin lacks unchanged.
- Review: `internal/fabricengine/template.yaml` documents the new key as D1 says.
- Review: `pattern/PATTERN-pair-remote.md`'s Archive tags are kept section becomes the expiry rule of D3 to D5, naming the guard as its enforcement within `internal/fabricengine`,
  and states that a tag's age is the committer date of its run's last record commit, so a run idle past the value loses its records at the first attempt after its teardown.
- Review: `pattern/PATTERN-fabric-boundary.md`'s Store housekeeping says housekeeping also expires the records store's archive tags on origin past `fabric.origin_archive_tag_retention_days`,
  and replaces its sentence that housekeeping holds none of the destructive guard's banned tokens with D4's token-scoped exemption, which lets housekeeping call the new delete and no other banned token.
  It says the file that exemption names is the only one in the package that may hold the new delete token, the whole-file allowlisted files included.
  Its sentences that origin's copy is never deleted and that a deleted archive tag stays fetchable from origin are rewritten for the origin expiry and D5's rule.
  Its opening premise that housekeeping is no destructive primitive, and the conclusion that this is why it lives in its own file, are restated:
  housekeeping's deletes are irreversible now, and the lease with D4's token-scoped exemption is their gate,
  and Destruction chokepoint's sentence naming the leased push of `boltsquash.go` as the one exception names housekeeping's exemption too.
- Review: `internal/reportengine/doc.go` says a run no longer reports once origin expired its tag past `fabric.origin_archive_tag_retention_days` and this machine holds no local copy of it.
- Review: the `PATTERN.md` line of `PATTERN-pair-remote` reads as PATTERN changes below.

## PATTERN changes

- `PATTERN-pair-remote` — changes: Record pushes, pair teardown, tag deletion: hub-round background push per repo on milestone or max age, records then code, host outages awaited machine-wide, yields only to Bolt holds; only locked `pairteardown` tears down; only housekeeping expires archive tags, origin's leased. (test)

## Notes for the plan writer

- The daily job's shape, state memory and event recording follow `internal/dobbyengine/boltsquash.go`; the verb's wiring follows how the prime dobby reaches the board squash verb.
- The origin listing and the by-SHA fetch of origin-only commits already exist for `lym report` in `internal/fabricengine/snapshotrecords.go` (`RecordsArchiveTags`) and for local expiry in `remoteTagsUnder`.
  `RecordsArchiveTags` returns an error for the whole listing on one failed fetch or log, so the verb reuses its listing and fetch but not its error handling.
- The pending-teardown record is read through `internal/fabricengine/pendingteardown.go`.
