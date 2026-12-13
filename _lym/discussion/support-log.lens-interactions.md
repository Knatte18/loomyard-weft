```yaml
lens: interactions
outcome: reported
```

Task: review the record's decisions for pairs that act on the same state, and check the acceptance criteria and constraints against the decisions they touch.

**Findings**

1. **MEDIUM — D3 × D4: holding the teardown lock conflicts with batched deletes.**
   - D3 holds each slug's teardown lock "until the slug's deletes are done".
   - D4 sends up to a fixed count of refs per git push, across slugs, in the push round.
   - A batch that spans many slugs must therefore hold every slug's lock through one push. The first backlog is over a thousand tags, so that could be hundreds of locks at once.
   - The other choice is one push per slug, which loses the batching D4 asks for.
   - The record names neither choice, nor the order in which locks are taken. Fix: say the batch is formed from the slugs whose locks are held, and that the locks are released after that batch's push.

2. **MEDIUM — D5 × D3: D5 lacks D3's leftover-branch protection.**
   - D3 keeps every tag of a slug whose records branch origin still holds, so `Add`'s replace coverage holds.
   - D5 drops a local tag past the retention that origin lacks, with no such check.
   - Case: a teardown child died after pushing the records branch but before pushing the tag. Origin then holds the branch, and the only copy of the covering tag is local.
   - D5 deletes that local copy. The re-run child's push of "tags an earlier teardown left on this machine alone" then has nothing to push, so the leftover branch can never be covered or swept.
   - That errs on keeping, but D3's stated invariant is broken locally and the record does not say so. Fix: give D5 the same skip for a slug whose records branch is on origin.

3. **MEDIUM — D4 × the `PATTERN-fabric-boundary` constraint: more background text goes stale.**
   - The Store housekeeping background also says housekeeping "holds none of the destructive guard's banned tokens". It gives that as the reason the file lives outside `destroy.go`.
   - D4 bans the new token and allowlists `housekeeping.go`, which makes that sentence false.
   - The Constraints and the Review bullet name only the "origin's copy is never deleted" sentence. Fix: add the banned-token sentence and its allowlist reason to the Review bullet.

4. **LOW — D5 × the existing local expiry: which retention selects the tags is unclear.**
   - Today's code lists origin only when a tag is past the local retention, which defaults to 30 days.
   - When the origin retention is shorter than the local one, D5 has to select by the origin retention itself.
   - The record implies this ("past the origin retention") but never says the two cuts are computed independently.

5. **LOW — D2 × D3/D4: which outcomes end the day is not stated.**
   - D2 retries hourly after a failed attempt.
   - D3 counts an unlistable origin as failed.
   - Neither says whether an attempt with refused refs, or with slugs kept because their lock was busy, ends the UTC day.
   - D3 implies that busy-lock keeps wait until the next day. The record should name which outcomes close the day, as `finishBoltSquash` does for the board squash.

6. **LOW — D1 is silent on negative values.**
   - D1 defines `0` as off and caps values above 36500.
   - It does not say what a negative value means. The local key floors such a value to 1, which would read as "on, 1 day" here.
   - Fix: state that any value below 1 is off, and add that case to D1's criterion.

**Pairs checked**
- D1 × D2 (the D1 value as D2's start condition): held.
- D1 × D5 (the D1 value as D5's condition): held.
- D2 × D3 (the root-owner gate, with the teardown lock taken from the dobby): held.
- D2 × D3/D4 (outcomes and retry): finding 5.
- D3 × D4 (the lock span against batching): broken, finding 1.
- D3 × D5 (protection rules): broken, finding 2.
- D3 × D6 (a resurrected tag is deleted again by the next attempt, leased on its read commit): held.
- D5 × D6 (stale local copies that are pushed back): held.
- D5 × the teardown during Remove (the slug being torn down is excluded, and other slugs' locks are taken on one try with no deadlock): held.
- D4 × D5 (the local `update-ref -d` is not the banned token): held.
- D4 × the `PATTERN-fabric-boundary` constraint: finding 3.
- D5 × the existing local rule: finding 4.
- D3 × the `CleanupRemoteWarp` open risk: held, since it errs on keeping.
- The PATTERN change line against D3 to D5 (the guard backs "(test)", and the line is within the 280-character cap): held.
- The criteria for D1 to D6 against their decisions: each id is covered. The D1 criterion lacks the negative case (finding 6). The D3/D4 broad test does not cover finding 1's lock span.

Tool calls: none; my context already held everything this lens needed.
