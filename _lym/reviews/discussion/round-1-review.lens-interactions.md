```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked each pair of decisions that act on the same state, then each criterion and constraint against the decisions it touches.

**Pairs checked**
- D1×D2: held. D2's start gate reads D1's on/off rule, where below 1 means off.
- D1×D3: held. Off deletes nothing, and the 36500 clamp applies to both.
- D1×D5: held. D5 runs only while D1 is on and cuts on the origin retention, kept apart from the machine key.
- D1×(machine key `fabric.archive_tag_retention_days`): held. Today's rule needs origin to hold the tag and D5 needs it absent, so they never compete. Either order of the two retentions works.
- D2×D3: broken. When the listing succeeds but the by-SHA fetch fails, the record does not say whether the day ends. See finding 2.
- D2×D4: held. The day ends whatever the deletes' outcomes, and D4 counts the refusals. A batch that fails wholesale after the listing also ends the day, as D2 states.
- D2×D6: held. The daily retry limits a pushed-back tag's life to a day.
- D3×D4: held. The lease is the commit D3 read. An archive tag's name holds its own commit, so only an outside writer can move one.
- D3×D5: broken. D3 says an origin it cannot list deletes nothing, and D5 has no twin of that rule for its new reads. See finding 1.
- D3×D6: held. The pushes are per slug: `CleanupRemoteWarp` and the owed-tag push send only the tags of the slug they tear down (`internal/fabricengine/cleanupremotewarp.go:25`). D3 deletes a pushed-back tag at the next attempt.
- D5×D6: held. A machine that never removes a pair keeps stale copies (D5 says so). D6 pushes them back only for a slug it tears down again, and D3 deletes them the next day.
- D3×(teardown order on another machine): held as stated. Tags are listed before branches. The idle-pair loss once the branch is gone is acknowledged in D3.
- D4×D5: held. D5 deletes with a raw `update-ref -d` through `gitexec.Run`, which is not the new banned token.
- D4×(one-repository layout): held. `shownRef` leaves `refs/lym/tags/...` whole. That matches git's `(delete) -> <full ref>` line for the refused case, and the deleted line carries no arrow, so it reads as success.
- Criteria D3,D4 tier-1 × D5 tier-1: held. They are one broad test over both layouts.
- Criterion D2 ("a listed one ends the day") × D3's "undatable is kept": ambiguous; same defect as finding 2.
- Constraint `PATTERN-fabric-boundary` × D2/D3/D5: held. The verb and the local rule stay in `housekeeping.go`, and the dobby only calls the verb.
- Constraint `PATTERN-pair-remote` "Slug remote order" × D3's "takes no teardown lock": held. That rule binds branches, not tags.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md` D5: D5 does not say what an unread origin does.
   - D3 states that an origin that cannot be listed deletes nothing. D5 adds two origin reads, the tag listing for "origin no longer holds" and the records-branch listing for the third keep, and states no failure rule for either.
   - Read naively, a failed listing is an empty map. Every local tag past the cut would then read as "no longer held" with no standing branch. It would be deleted unless the slug is being removed or has a pending-teardown record.
   - Today's code keeps every tag on an unread origin (`internal/fabricengine/housekeeping.go:203-207`), but D5 is computed "on its own", so that early return does not obviously cover it.
   - Fix: D5 states that a failed read of origin's tags or branches keeps every tag that D5 alone would drop.

2. LOW, consistency, `_lym/discussion/decision-record.md` D2 with D3: a fetch failure can be read two ways.
   - D2 ends the day for an attempt that "listed origin's tags and branches". It retries an attempt that "stopped before its deletes".
   - D3 keeps "a tag whose date cannot be read", and dating needs a by-SHA fetch after the listing. The existing `RecordsArchiveTags` returns an error on a failed fetch (`internal/fabricengine/snapshotrecords.go:258-260`).
   - A failed fetch after a good listing is therefore either "listed": the old tags are kept as undatable and the day ends with no retry. Or it is "stopped before deletes" and is retried hourly. D2's criterion ("a listed one ends the day") does not settle which.
   - Fix: D2 or D3 names which one a fetch failure is. The likely choice is "stopped before its deletes, retried", since otherwise one transient fetch failure wastes the day.

Tool calls:
1. Grep of `internal/fabricengine/cleanupremotewarp.go` and `internal/fabriccore/remotewarp.go`, to check whether `CleanupRemoteWarp`'s owed-tag push is per slug (for D5×D6 and D3×D6). The manifest named `CleanupRemoteWarp` only by its definition line.

I created no throwaway repository.
