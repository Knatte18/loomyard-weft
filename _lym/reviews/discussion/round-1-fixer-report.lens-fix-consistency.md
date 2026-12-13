```yaml
lens: fix-consistency
outcome: reported
```

Task: check, under the fix-consistency lens, that the round-1 fix to the decision record and support log agrees with the sibling text it touches.

**1. LOW: D1's template comment did not get F14's correction.**
- Changed text: Constraints, "A run leaves `lym report` and the gate report's fixer tally once origin expired its tag and this machine's compaction has dropped its copy". The `internal/reportengine/doc.go` Review bullet was corrected the same way.
- Problem: D1's first template-comment sentence still says `lym report` and the fixer tally "then no longer read runs past it", meaning once origin deletes the tag. That is wrong on any machine whose local copy remains, including the root owner, which deletes on origin but compacts only at a removal.
- Evidence: decision-record D1, the sentence just before the added F7 lines. The review's F14 premise is that `RecordsArchiveTags` lists local tags first (snapshotrecords.go:224-228).

**2. LOW: the Constraints bullet on `PATTERN-fabric-boundary` still says only one background section changes.**
- Changed text: the fabric-boundary Review bullet now also rewrites Destruction chokepoint's sentence naming `boltsquash.go` as the one exception (F15).
- Problem: the bullet still reads "The entry's line stays as it is; its Store housekeeping background changes." Destruction chokepoint now changes too.
- Evidence: decision-record Constraints, first bullet. `pattern/PATTERN-fabric-boundary.md:99` holds the Destruction chokepoint sentence, apart from Store housekeeping at :147-172.

**3. LOW: a support-log rejected alternative now contradicts D5's new lock keep.**
- Changed text: D5's new keep condition, "its slug's teardown lock is held exclusive, probed with a shared try-lock…".
- Problem: the Rejected alternatives entry "Guard D3 and D5 with the slug's teardown lock taken on one try" still says that "read order, the branch rule and the pending-teardown record guard the same cases", so D5 has no lock. The new Review rounds note explains the difference, but the entry itself was left as it was.
- Evidence: support-log.md:57 against decision-record D5's third keep bullet.

**4. LOW: ledger Q6 still gives the verb's batching as the Windows bound.**
- Changed text: D4, "that cap, sized so one push stays within Windows' command-line limit, is the bound, whatever other callers queue", and "The verb hands the operation the tags in batches of a fixed count", which no longer gives a sizing reason.
- Problem: Q6 still reads "fixed-size batches. Why: … the first backlog exceeds a Windows command line", so the reason for the bound sits on the verb's batches instead of the round's cap.
- Evidence: support-log.md:71.

**5. LOW: D5's tier-0 table has no other-prefix row.**
- Changed text: D5's fourth keep, "origin holds a records branch of its slug, matched whatever prefix it was made under, as in D3".
- Problem: the D3 tier-0 criterion gained a row for a branch made under another prefix. The new D5 tier-0 criterion lists only "one whose slug has an origin records branch", so D5's prefix-independent match is unpinned. This selection is the only guard on the last local copy.
- Evidence: decision-record Acceptance criteria, the D3 bullet against the new D5 tier-0 bullet.

**6. LOW: the new clone-check rule in D5 has no acceptance criterion.**
- Changed text: D5, "`countCommitsOriginLacks` and `tagsOriginLacksByTree` … count as no work a local `archive/` tag … that no keep condition above keeps".
- Problem: every other D5 behaviour has a criterion, but none covers the clone rule. Applied wrongly, this rule lets a `--reset` clone discard a kept tag, which is data loss. The rule also does not say what happens with the retention off; D1 says only that D5's "added rule does not run".
- Evidence: decision-record Acceptance criteria, both D5 bullets. Neither names `clone.go` or the existing-hub refusal.

I made no further tool calls and created no throwaway repositories.
