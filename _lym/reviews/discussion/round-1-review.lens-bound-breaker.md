```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked the decision record's bounds, guards, ordering promises and claims about existing code.

**Claims attacked**
- D1, the cap lowers a value above 36500 the same way the local retention's cap does: held (`internal/fabricengine/config.go:52,57`).
- D2, one deleter per hub through the root-owner gate: partly broken. The Owner seam returns empty when no owner is recorded, and I could not confirm in the wiring how an empty owner is judged.
- D3, listing tags before branches catches a teardown elsewhere: held for the order inside one teardown, where the tag push comes before the origin branch delete (`internal/fabriccore/teardownchild.go:207-224`).
- D3 and D5, the branch rule keeps a standing branch's covering tags and leaves `Add`'s replace rule untouched: broken. A records branch's name carries a machine-local prefix.
- D3, the origin-only commit is fetched by SHA "as `lym report` does" and an undatable tag is kept: broken for the claimed reuse. The existing reader fails its whole listing on one bad commit.
- D4, each ref gets its own outcome and a refused ref fails no other: held. In a throwaway test, git gave per-ref lines, and the push round's parser reads `(delete) -> ref` lines and treats an unlisted deleted ref as success (`internal/gitrepo/pushround.go:264-276`).
- D4, a leased delete of a tag already gone from origin: held as a refusal. git reports `! [rejected] (delete) -> archive/s/gone (stale info)`.
- D4, the operation runs "under the remote-refs lock": broken.
- D4, the batch size with "the few refs another caller's round may add" stays under the Windows command-line limit: unbounded.
- D4, the guard allowlists `housekeeping.go` "alone for it": broken.
- D5, the pending-teardown record covers every tag a teardown child still has to push: broken in two windows.
- D5, behaviour when origin cannot be listed: unstated, so I could not test it.
- D6, the daily attempt bounds a pushed-back tag's life to a day: held.
- Constraints, the git tag auto-follow fact that archive tags name commits no branch reaches: partly broken.
- Constraints, the pending-teardown record is removed only once no step failed: held (`internal/fabricengine/remoteteardown.go:612-617`).

**Findings**

1. BLOCKING, design. Location: `_lym/discussion/decision-record.md` D4, the guard paragraph and its Rationale.
   - Summary: the guard's allowlist exempts a whole file, so allowlisting `housekeeping.go` drops every banned token there (`RemoveAll(`, `.DeleteRemoteBranch(`, `.UpdateRemoteBranchLeased(` and the rest), not only the new delete token.
   - The stated bound "housekeeping is the one file that may call the operation" is therefore false.
   - Fix: either the record makes the guard allow one token in one file, or it states the real bound: after this change, any destructive token in `housekeeping.go` is held only by review.
   - Evidence: `cmd/lym/destructiveguard_test.go:23` ("The allowlist is per-file, so a new raw removal added inside an allowlisted file goes uncaught") and `:217-219` (an allowed file skips every token).

2. MEDIUM, design. Location: D3's third bullet and D5's third keep condition.
   - Summary: a records branch is named `RecordsBranchName(BranchPrefix + slug)`, and `branch_prefix` is a machine key. The root owner's verb maps origin branches to slugs with its own prefix.
   - Counterexample: machine B uses another prefix and has a leftover records branch on origin. That branch maps to no slug, so its old covering `archive/<slug>/*` tags are deleted while the branch stands. `Add`'s replace rule then finds no covering tag. The same gap applies to a teardown on B that pushed its tag and has not yet deleted its branch.
   - Fix: match a slug against every records branch whatever its prefix, or keep any tag whose commit is a records branch's tip or an ancestor of one.
   - Evidence: `internal/fabricengine/remoteleftover.go:76`, `internal/fabricengine/config.go:143` (`branch_prefix` is `CategoryMachine`), `internal/fabriclayout/refnames.go:33-43` (a tag's slug carries no prefix).

3. MEDIUM, design. Location: D5's second keep condition and its Rationale ("keeps a tag a running or dead child is still to push").
   - Window (a): a removal runs its compaction at `SeamPairHandOver`, before its own `finish` writes the record. A concurrent removal of another slug on the same machine has already made its local tag but has no record yet. If origin lacks that slug's records branch, D5 deletes the only copy.
   - Window (b): a failed `writePendingTeardown` is only logged. If the child then dies before its tag push, no record keeps the tag.
   - Fix: also keep a slug whose teardown lock is held, probed shared the way `PendingTeardowns` already does, or write the record before the local tag is made.
   - Evidence: `internal/fabricengine/runners.go:666-672`, `internal/fabricengine/remoteteardown.go:485-487`, `internal/fabricengine/pendingteardown.go:128-136`.

4. MEDIUM, design. Location: D5.
   - Summary: D5 adds a read of origin's tags (for "origin no longer holds") and of origin's records branches, but never says what happens when either read fails.
   - Today's rule keeps every tag on a failed read. A plan that treats a failed read as an empty listing deletes every expired local copy.
   - Fix: state that an origin whose tags or branches cannot be listed keeps every local tag.
   - Evidence: `internal/fabricengine/housekeeping.go:203-207` (today's keep-all on a failed read).

5. LOW, consistency. Location: D4, "runs in the repository's push round under the remote-refs lock".
   - Summary: the push round takes its own round lock, and the existing leased deletes run outside the remote-refs lock, which covers only the tracking-ref write afterwards. Tags have no tracking ref.
   - Fix: say "under the push round's lock".
   - Evidence: `internal/gitrepo/pushround.go:115`, `internal/gitrepo/push.go:382-383`.

6. LOW, design. Location: D4's batch bound.
   - Summary: a round sends every request queued for a URL in one git push with no cap, and a process that sets a round window gathers more. "The few refs another caller's round may add" bounds nothing.
   - Also, `pushInRound` queues one refspec per call. A batch needs a new entry point that queues many requests, which D4 does not name.
   - Fix: cap the refs per git push inside the round, or state the bound the round itself enforces.
   - Evidence: `internal/gitrepo/pushround.go:175-224` and `:50-56`.

7. LOW, design. Location: D3's second bullet ("as `lym report` does ... a tag whose date cannot be read is kept").
   - Summary: `RecordsArchiveTags` fails the whole listing on one failed fetch or log read. It does not keep the one tag.
   - Copying it would fail every attempt, and every retry, because of one bad tag.
   - Fix: state that dating is per tag and a failure keeps that tag alone.
   - Evidence: `internal/fabricengine/snapshotrecords.go:258-272`.

8. LOW, decision-free design. Location: D2's gating and its Rationale ("origin sees one deleter per hub").
   - Summary: Owner returns an empty owner when none is recorded. Unless the hub wiring judges empty as elsewhere, every machine's prime dobby attempts.
   - Leases make those deletes harmless, but each machine reads the hub-wide retention from its own checkout. A machine that has not yet synced a raised retention deletes under the older, shorter one.
   - Fix: state the bound for an unrecorded owner, and read the hub-wide value at origin's tip.
   - Evidence: `internal/dobbyengine/loop.go:70-72`, `internal/dobbyengine/boltsquash.go:130-134`.

9. LOW, consistency. Location: Constraints, the tag auto-follow fact ("Archive tags name commits no branch reaches").
   - Summary: the tags D3 keeps for a standing branch can name that branch's tip, which a fetch reaches and auto-follows.
   - Fix: narrow the premise to "most archive tags".
   - Evidence: `internal/fabriccore/teardownchild.go:203-212` (tags at `side.Tip` and at the origin tip).

**Tool calls**
- Grepped `internal/beamcli/dobbyprime.go` and the `pushOwedTagsByRule` definition, to judge the Owner wiring and the owed-tag push path. The manifest lacked both; the Owner wiring was not found.
- Grepped `BranchPrefix` in fabricengine and fabriclayout and read `ArchiveTagSlug`, to learn how a records branch maps to a slug. The manifest lacked the branch naming.

I created no throwaway repository.
