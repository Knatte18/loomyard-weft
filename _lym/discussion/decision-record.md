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
The template comment says it deletes run records on origin for good, that `lym report` and the gate report's fixer tally then no longer read runs past it, and that it is hub-wide so no machine overrides it.
The run changes only the shipped template; the operator or the hub orch, working from the prime worktree, sets the hub's value.

Rationale: the deletion is irreversible and shared by every machine of the hub, so it is a hub-wide value and ships off, as `fabric.bolt_squash` did.
The existing `fabric.archive_tag_retention_days` stays a machine key for local copies only.

### D2 — The prime dobby runs the expiry once a day

The prime dobby gets a daily job modelled on its board squash in `internal/dobbyengine/boltsquash.go`:

- It is due once per UTC day, and its memory lives in a new field of the dobby's state record.
- An attempt starts only with D1's retention on, the hub's root not read as owned by another machine, and no hub pause.
- The fabric verb runs off the tick on its own goroutine, and the loop's binary check waits for an attempt in flight.
- An attempt that listed origin's tags and branches ends the UTC day, whatever its deletes' outcomes.
  An attempt that could not list them, or stopped before its deletes, is failed and retried at most hourly that day.
- Each attempt writes one dobby log line, and an outcome that differs from the last attempt's, or falls on a new day, records one hub event of a new kind `archive-tag-expiry` through `internal/hubevents`.
  The event names how many tags were deleted, kept and refused.

Rationale: the root owner's prime dobby is the one place that runs a hub-wide daily origin rewrite today, so origin sees one deleter per hub (`PATTERN-owner-machine`).

### D3 — Which origin tags the verb deletes

The fabric verb lives in `internal/fabricengine/housekeeping.go`, with its rule in `internal/fabriccore/housekeeping.go` and tested at tier 0 (`PATTERN-fabric-core`).
It reads origin through the records store's namespace, so both hub layouts run the same code (`PATTERN-single-repo-hub`).
It lists origin's archive tags first and origin's records branches after, so a teardown elsewhere that pushed a tag before the listing is seen with its branch, if that branch still stands.
A tag is deleted only when all hold:

- it is under the `archive/` prefix and its slug parses;
- the committer date of the commit it names is before now less the retention, a date exactly at the cut staying;
  an origin-only commit is fetched by SHA to read it, as `lym report` does, and a tag whose date cannot be read is kept;
- the branch listing holds no records branch of its slug, so a leftover branch's covering tag stays and `Add`'s replace rule is untouched.

An origin that cannot be listed deletes nothing.
A tag's age counts from its run's last record commit, so a teardown of a pair idle past the retention, on any machine, may see its fresh tag expired at the next attempt, once its branch is gone from origin.
The first attempt on a machine whose store lacks old commits downloads them to date them; they become unreachable once deleted and go at that store's next full gc.

Rationale: the bounds keep every tag a standing origin branch or an unreadable date may still need, and delete only records whose run went quiet past the retention.
The verb takes no teardown lock: that lock is machine-local and so guards nothing on another machine, while the read order and the branch rule hold on every machine.

### D4 — Leased, batched deletes through a new gitrepo operation

`internal/gitrepo` gains a leased remote tag delete that takes the namespace and, per tag, the commit the verb read; git refuses a tag that moved since.
It runs in the repository's push round under the remote-refs lock and gives each ref its own outcome.
The verb hands it the tags in batches of a fixed count small enough that one git push, with the few refs another caller's round may add, stays within Windows' command-line limit.
A refused or failed ref is kept and counted, and fails no other ref.
The destructive guard in `cmd/lym/destructiveguard_test.go` bans the new operation's call token in `internal/fabricengine`, and allowlists `internal/fabricengine/housekeeping.go` alone for it.

Rationale: the lease is the same protection the local expiry and the board squash rely on.
The guard's bound: within `internal/fabricengine`, housekeeping is the one file that may call the operation; outside it, `PATTERN-fabric-boundary` keeps the call out by review.

### D5 — Local copies follow origin's expiry

While D1's retention is on, the records store's daily compaction in `housekeeping.go` adds a rule beside today's:
a local archive tag past the origin retention that origin no longer holds is deleted too, by `update-ref -d` with the commit it names.
The cut is computed against the origin retention on its own, so a tag between a shorter origin retention and the local one is reached.
Such a tag is kept while any of these holds:

- its slug is the one the removal tears down;
- this machine holds a pending-teardown record for its slug, which the teardown command writes before it hands the job to its detached child and which the child removes only once no step failed;
- origin holds a records branch of its slug.

Today's rule for both stores is unchanged.

Rationale: without it, every machine keeps the expired records forever, because today's rule drops a local tag only while origin holds it.
The pending-teardown record keeps a tag a running or dead child is still to push, and the branch rule keeps D3's leftover coverage locally.
A tag past the retention that no machine ever pushed is lost with it, which is the same loss D3 makes for a pushed one.
A machine that removes no pair runs no compaction, so its copies stay until its next removal.

### D6 — Tags pushed back after expiry are left to the next attempt

Every path that pushes a slug's local archive tags origin lacks, such as a teardown child's push of an earlier teardown's tags, `CleanupRemoteWarp` and the owed-tag push, is unchanged.
A machine whose stale copy such a path pushes back gives origin a tag past the retention, which the next daily attempt deletes again.

Rationale: those pushes protect tips before an origin branch delete, and the daily attempt bounds a pushed-back tag's life to a day.

## Constraints

- `PATTERN-fabric-boundary`: archive-tag expiry, local and on origin, stays in `internal/fabricengine/housekeeping.go`, and no git runs outside fabric.
  The entry's line stays as it is; its Store housekeeping background changes.
- `PATTERN-pair-remote`: its Archive tags are kept rule is replaced (see PATTERN changes).
- `PATTERN-gitrepo-client-boundary`: the new delete is a `gitrepo` operation; fabric parses no git output.
- `PATTERN-config-layers` and `PATTERN-config-key-names`: the key is a named constant in `internal/fabricengine/config.go`, rendered in messages through `configengine`'s key-name helper.
- `PATTERN-hub-events`: the new event kind is recorded only through `internal/hubevents`, and a failed write fails no attempt.
- `PATTERN-file-length`: `housekeeping.go` and the `internal/dobbyengine` files stay under the cap; the job may take a file of its own.
- A lightweight tag carries no date, so a tag's age is the committer date of the commit it names; `fabriccore.ExpiredArchiveTags` already dates this way.
- Git fact, pinned by git-push(1), `--force-with-lease=<refname>:<expect>`: the lease protects any ref, a tag included, and a push of an empty source deletes it only while the remote ref is at `<expect>`.
  D4's test pins the refusal of a moved tag.
- Git fact, pinned by git-fetch(1), Tag auto-following: a fetch without a tag refspec brings only tags pointing into the history it fetches.
  Archive tags name commits no branch reaches, so a two-repository hub's records clone does not download them;
  a one-repository hub's records store fetches `refs/lym/tags/*` and does.
  So the expiry saves origin's storage, one-repository clones and fetches, and (through D5) the local stores.
- GitHub fact, pinned by GitHub's docs page "Removing sensitive data from a repository": objects a deleted ref leaves unreachable stay in origin's storage until GitHub's own garbage collection, which lym does not schedule.
- A run whose tag is expired leaves `lym report` and the gate report's fixer tally; a value below twelve weeks shortens `lym report`'s default window.
- `CleanupRemoteWarp` treats a branch as fabric-managed when origin holds its records branch or an archive tag, so a leftover code branch whose slug's tags expired is kept, not swept.

## Auto-mode assumptions

- D1's default off, Scope's exclusion of the code store's tags and D2's root-owner gating are auto-picks (support log Q1 to Q3).
  The saving reaches origin only once the operator or the hub orch sets a value.

## Open risks

None.

## Acceptance criteria

- D1: a tier-0 test of the key's reading pins that `0`, a negative value and an unset key read as off and a value above 36500 as 36500.
- D2: a tier-0 test of the daily job, in the shape of `TestSquashBoardDaily`, pins that an attempt starts once per UTC day with the retention on, the root owned here and no pause;
  that a failed attempt retries after an hour while a listed one ends the day; that a pause, another owner or the retention off starts none; and that a changed outcome records one `archive-tag-expiry` event.
- D3: a tier-0 test of the fabriccore rule pins the selection over one table: a tag past the cut is chosen, one at the cut is kept, a tag whose slug has an origin records branch is kept, an undatable tag is kept, an unparsable slug is kept.
- D3, D4: one broad tier-1 fabricengine test, over both hub layouts, runs the verb against a hub whose origin holds old and young archive tags and a slug with a standing origin records branch;
  afterwards origin holds the young tags and the branch's slug's tags, and lacks only the old ones.
  The same test moves one old tag on origin between the read and the delete and finds it kept and counted as refused.
- D4: `cmd/lym/destructiveguard_test.go` fails on the new delete token in any `internal/fabricengine` file but `housekeeping.go`.
- D4: a `gitrepo` test pins the leased tag delete: a tag at its expected commit is deleted and one moved is refused, in a push of more refs than the batch count.
- D5: the broad tier-1 test's records store, after a removal's daily compaction with the retention on, has dropped its local copies of the tags origin expired,
  and keeps a local tag past the retention whose slug has a pending-teardown record.
- Review: D6 — the change leaves every push of tags origin lacks unchanged.
- Review: `internal/fabricengine/template.yaml` documents the new key as D1 says.
- Review: `pattern/PATTERN-pair-remote.md`'s Archive tags are kept section becomes the expiry rule of D3 to D5, naming the guard as its enforcement within `internal/fabricengine`.
- Review: `pattern/PATTERN-fabric-boundary.md`'s Store housekeeping says housekeeping also expires the records store's archive tags on origin past `fabric.origin_archive_tag_retention_days`,
  and replaces its sentence that housekeeping holds none of the destructive guard's banned tokens with the allowlist entry D4 adds.
- Review: `internal/reportengine/doc.go` says a run whose tag origin expired past `fabric.origin_archive_tag_retention_days` no longer reports.
- Review: the `PATTERN.md` line of `PATTERN-pair-remote` reads as PATTERN changes below.

## PATTERN changes

- `PATTERN-pair-remote` — changes: Record pushes, pair teardown, tag deletion: hub-round background push per repo on milestone or max age, records then code, host outages awaited machine-wide, yields only to Bolt holds; only locked `pairteardown` tears down; only housekeeping expires archive tags, origin's leased. (test)

## Notes for the plan writer

- The daily job's shape, state memory and event recording follow `internal/dobbyengine/boltsquash.go`; the verb's wiring follows how the prime dobby reaches the board squash verb.
- The origin listing and the by-SHA fetch of origin-only commits already exist for `lym report` in `internal/fabricengine/snapshotrecords.go` (`RecordsArchiveTags`) and for local expiry in `remoteTagsUnder`.
- The pending-teardown record is read through `internal/fabricengine/pendingteardown.go`.
