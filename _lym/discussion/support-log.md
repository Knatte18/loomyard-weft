# Support log — weft-archive-tag-expiry

## Interview

Autonomous run: no operator answered; every pick below is an auto-pick, recorded in the question ledger.

### Turn 1 — exploration

Read the board entry (T4) and the board; the one touching entry is note E3 (`bolt-squash-dail-followup-fedcc1`), about report loss from the board squash, which this task's report loss parallels but does not overlap.
No `Decision for weft-archive-tag-expiry:` note exists.
Two explore subagents mapped archive tag creation, push and readers, and the local expiry in housekeeping.
Read in session: both housekeeping files, the dobby's board squash job, `CleanupRemoteWarp`, the PATTERN backgrounds of pair-remote, fabric-boundary, bolt-squash and single-repo-hub, the destructive guard's token list and the report engine's doc.
Measured: 2135 local and 2133 origin archive tags in the records store, oldest committed 2026-09; the hub is two-repository.

### Turn 2 — design, self-settled

Scope, owner, retention key, selection bounds, lease, local follow-up and the push-back case were settled as D1 to D6 (ledger Q1 to Q8).

### Turn 3 — lens review

Six lens forks returned a report each; none returned without one.
Findings, merged across lenses:

- interactions 1, walkthrough 1, existing-paths 3, walkthrough 2 (teardown lock vs batching; a lock file per long-gone slug): fixed by dropping the teardown lock from D3 and D5.
- existing-paths 1, bound-breaker 2 (the lock is machine-local; read-order gap across machines): fixed; D3 lists tags before branches and states the cross-machine bound.
- bound-breaker 1 (a dead child's tag lost to D5): fixed; D5 keeps a slug with a pending-teardown record (written before the child is handed the job, removed only on success).
- interactions 2 (D5 lacks D3's branch rule): fixed; D5 keeps a slug whose records branch origin holds.
- interactions 3 (fabric-boundary banned-token sentence goes stale): fixed in the Review bullet.
- interactions 4, walkthrough 3 (D5's cut unclear): fixed; D5 computes the origin cut on its own.
- interactions 5 (which outcomes end the day): fixed in D2.
- interactions 6 (negative values): fixed in D1 and its criterion.
- walkthrough 4 (cited config test table may not exist): fixed; D1's criterion names a new tier-0 test.
- walkthrough 5, bound-breaker 3 (by-SHA dating downloads the backlog): fixed; stated in D3.
- bound-breaker 4 (guard covers fabricengine only): fixed; D4 states the bound.
- bound-breaker 5 (batch bound vs round's other refs): fixed; D4 sizes the batch with headroom.
- bound-breaker 6 (a machine with no removals keeps copies): fixed; stated in D5.
- existing-paths 4 (owed-tag push missing from D6): fixed; D6 covers every such push.
- existing-paths 2 (D5 lock partly redundant): moot, the lock is gone.
- existing-paths 5 (reused slug's report walk reads further back): rejected; bounded, no behaviour to change.
- leanness 1 (D6 rationale argues the rejected filter): fixed; rationale shortened.
- leanness 2 (Open risks hold no parent question): fixed; both moved to Constraints, Open risks reads None.
- leanness 3, 4 (stale tallies in Constraints): fixed; cut.
- leanness 5 (fetch and GitHub facts are rationale): rejected; they are the researched facts the design rests on, which Constraints must hold with their pins.
- leanness 6 (Auto-mode assumptions repeat): fixed; reduced to a pointer.
- leanness 7, 8 (repeats in D3 and Notes): fixed; cut.
- leanness 9 (D6 bullet opening): fixed; opens `Review:`.
- board-scope 1 (shipping off leaves the saving waiting; add an Open risk): rejected as an Open risk, since shipping off is a call this step makes; stated in Auto-mode assumptions instead.

## Rejected alternatives

- **Ship the origin retention on with a default number of days.** Rejected: the delete is irreversible and hub-wide; `fabric.bolt_squash` set the precedent of shipping such a rewrite off.
- **Reuse `fabric.archive_tag_retention_days` for origin.** Rejected: it is a machine key, and origin is shared; machines with different values would fight over origin.
- **Run the expiry inside a pair removal's housekeeping, as the local expiry does.** Rejected: every machine would delete on origin; the root owner's prime dobby gives one deleter per hub.
- **Expire the code store's archive tags on origin too.** Rejected: outside the entry, which names the records store; those tags guard code of cancelled runs.
- **Filter every push of tags origin lacks by the origin retention (instead of D6).** Rejected: a teardown of an idle pair makes a fresh tag dated by an old commit; filtering it would make the child's origin branch delete refuse and strand the branch.
- **Floor the origin retention at the report window (twelve weeks).** Rejected: the operator picks the value; the template comment states the report effect.
- **Guard D3 and D5 with the slug's teardown lock taken on one try.** Rejected after lens review: the lock is machine-local, creates a lock file per long-gone slug, and would have to be held across a batched push; read order, the branch rule and the pending-teardown record guard the same cases on every machine.
  D5 later gained a probe of an existing lock file that holds no lock, for a removal on this machine before its record is written (round 1).
- **Delete with an unleased push.** Rejected: a tag moved since the read would be lost; the lease costs nothing.

## Review rounds

- Round 1: fifteen findings, all fixed in the decision record.
  F3's branch match is widened from a name ending in `/<slug>` to one ending in `<slug>`, since `fabric.branch_prefix` need not end in a slash.
  F5's lock keep only probes an existing lock file and holds no lock, so it differs from the rejected teardown-lock guard.
  F11 is closed by a cap on the refs one push of the round carries.

## Question ledger

- Q1 (auto-pick): Default of the origin retention? — Off (`0`), operator sets days. Why: irreversible, hub-wide; matches `fabric.bolt_squash`.
- Q2 (auto-pick): Which repository's tags? — Records store only. Why: the entry's title and measurement name it.
- Q3 (auto-pick): Who runs it? — The prime dobby on the root owner machine, daily. Why: one deleter per hub while a root owner is recorded, the lease guarding the rest; same as the board squash (`PATTERN-owner-machine`).
- Q4 (auto-pick): How is a tag's age read? — Committer date of the named commit. Why: lightweight tags carry none; the local expiry already dates this way.
- Q5 (auto-pick): Which tags are protected? — A slug with an origin records branch, read after the tags; an undatable tag. Why: keeps `Add`'s replace coverage and in-flight teardowns safe on every machine.
- Q6 (auto-pick): Lease and batching? — Leased per tag at the read commit, fixed-size batches, and a cap on the refs one push of the round carries. Why: no lost tag that moved; the first backlog exceeds a Windows command line, which the round's cap bounds.
- Q7 (auto-pick): Do local copies follow? — Yes, records store only, keeping a slug being removed, one with a pending-teardown record, one whose teardown lock is held and one with an origin records branch; an unread origin drops nothing. Why: today's local rule would keep expired copies forever.
- Q8 (auto-pick): Filter pushes that resurrect an expired tag? — No; the next attempt deletes it again. Why: a filter breaks an idle pair's teardown.
