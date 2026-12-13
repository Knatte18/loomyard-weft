---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed match, a records branch named `<slug>` or ending in `/<slug>`, misses a prefix without a trailing slash such as `hanf-`: `fabric.branch_prefix` is prepended as is (internal/fabricengine/template.yaml:1, `RecordsBranchName(t.cfg.BranchPrefix + slug)` at internal/fabricengine/remoteleftover.go:76) and no code requires a slash. D3 and D5 instead keep a tag while origin holds a records branch whose name, its records suffix removed, ends in `<slug>`; a longer name that happens to end in the slug only keeps a tag longer, which is the safe side."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The proposed condition, this machine's compaction has dropped its copy, misses a machine that never held a local copy, which drops out of the report as soon as origin expires the tag (snapshotrecords.go:224-243 lists local tags, then origin's). The Constraints bullet, the reportengine doc Review bullet and D1's template comment say instead that the run leaves the report once origin expired its tag and this machine holds no local copy of it."
  - id: F15
    disposition: fixed
---

# Fixer report — discussion, round 1

Every finding's premise held against the code.
The two facts the review left unverified were read:
the hub wiring passes an empty owner to `boardengine.OwnedElsewhere`, which returns false for it (internal/beamcli/dobbydeps.go:491-506, internal/boardengine/owners.go:223-225), so F13 holds;
`countCommitsOriginLacks` counts a local tag origin lacks by name and tree (internal/fabricengine/clone.go:665-714), and `ExistingHubRefusal` takes that work (internal/fabriccore/cloneflow.go:244), so F6 holds.

## Changes

All in `_lym/discussion/decision-record.md` unless named otherwise.

- F1: D4 now gives the guard a token-scoped exemption, one file and one banned token, exempting `housekeeping.go` from the new delete token only. D4's Rationale bound says housekeeping stays barred from every other banned token. The guard criterion pins both halves, and the fabric-boundary Review bullet names the token-scoped exemption.
- F2: D5 says an origin whose archive tags or records branches cannot be listed, or a store with no origin remote, drops no tag, as today's rule does on an unread origin. The D5 tier-0 table has an unread-origin row.
- F3 (fixed differently, see frontmatter): D3's third bullet and D5's branch keep match a records branch whatever prefix it was made under. The D3 tier-0 table has a row with another prefix, and the D5 table has one too.
- F4: D3's second bullet makes dating per tag. D2's day rule says a failed by-SHA fetch after the listing ends the day, its undated tags kept and counted, and the D2 criterion has that row. The Notes say the verb reuses `RecordsArchiveTags`'s listing and fetch but not its error handling.
- F5: D5 has a keep for a slug whose teardown lock is held exclusive. It is probed with a shared try-lock, and only when the lock file exists. D5's Rationale states the window it closes and the bound left by a failed pending-teardown write.
- F6: D5 makes `countCommitsOriginLacks` and `tagsOriginLacksByTree` count as no work an expired local tag that origin lacks and no keep condition keeps. A retention that is off or unread counts such tags as work, as today. A tier-1 criterion pins it.
- F7: D1's template comment and the pair-remote Review bullet say a tag's age is its run's last record commit's date, so a run idle past the value loses its records right after its teardown.
- F8: Constraints have the observed git 2.53.0 fact of the non-atomic leased multi-ref delete, pinned by D4's gitrepo test.
- F9: D5 puts its selection in `internal/fabriccore/housekeeping.go` beside `DroppableArchiveTags`, and a tier-0 table criterion covers it. The tier-1 D5 criterion stays.
- F10: D4 names the round lock and says the operation queues one round request per tag, each with its own lease.
- F11: the push round caps the refs one git push carries and splits a larger queue for one URL. That cap is the Windows bound. The verb's batch count bounds how many requests one call queues. The gitrepo criterion pins the split.
- F12: the gitrepo criterion pins per-ref outcomes for a deleted, a moved and an absent tag. The batch-count condition moved to the D3, D4 fabricengine criterion.
- F13: D2's Rationale states the bound with no recorded root owner: every prime dobby may attempt, and the lease and refused count cover it.
- F14 (fixed differently, see frontmatter): the Constraints bullet and the reportengine doc Review bullet name the local copy.
- F15: the fabric-boundary Review bullet rewrites the "never deleted" and "stays fetchable" sentences and extends the Destruction chokepoint exception to housekeeping.
- `_lym/discussion/support-log.md`: a Review rounds entry for round 1. Ledger Q3, Q6 and Q7 and the rejected teardown-lock alternative are brought in line with F5, F11 and F13.

No test was added or changed, since the target is a decision record, so no red-check applies.

## Self-check

Four forks returned a report each.

- fix-consistency, LOW, D1's template comment kept the old report claim: fixed (D1 now names the local copy).
- fix-consistency, LOW, Constraints' fabric-boundary bullet named only Store housekeeping: fixed (Destruction chokepoint added).
- fix-consistency, LOW, the support log's rejected teardown-lock alternative contradicted D5's lock keep: fixed (the entry notes the later probe).
- fix-consistency, LOW, ledger Q6 put the Windows bound on the verb's batches: fixed (it names the round's cap).
- fix-consistency, LOW, D5's tier-0 table had no other-prefix row: fixed.
- fix-consistency, LOW, and fix-way-forward, LOW, merged: the clone rule had no criterion and no rule for an unread retention. Fixed: an unread retention reads as off, and a tier-1 criterion pins it.
- fix-claims, LOW, the F8 bullet credited `pushedRefLines` with reading the deleted line as success: fixed (it now names `pushBatch`, which finds no line for that ref).
- fix-way-forward, MEDIUM, D2's "stopped before its deletes" overlapped the fetch-failure rule: fixed. The stop is a hub pause or a shutdown, and a fetch failure is no such stop.
- fix-proposal, MEDIUM, F15's bullet left Store housekeeping's "no destructive primitive" premise and its conclusion: fixed (the bullet asks for both to be restated around the lease and the exemption).
- fix-proposal, LOW, F14's condition missed a machine with no local copy: fixed differently from the review's text, see F14.
- fix-proposal, LOW, the verb's batch count had no stated purpose after the round cap: fixed (it bounds the requests one call queues).

## Disputed

None.

## Deferred

None.

## Rulings

None.
