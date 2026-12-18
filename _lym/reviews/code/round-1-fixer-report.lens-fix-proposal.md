```yaml
lens: fix-proposal
outcome: reported
```

Fix-proposal lens: I challenged the proposals the fixer applied as written for F1, F2 and F3. I found one MEDIUM and one LOW.

**Findings**

1. **MEDIUM, F2: two readers now decide "carried grant" by different rules.**
   - Changed text: `GrantedHardCap` in `internal/shedadapters/capgrant.go`, which now treats a grant as carried when its generation differs from the run directory's.
   - The grant-carried fact in `internal/shedadapters/escalationfacts.go:122` is still `facts.GrantCarried = grant.Escalation != digest`.
   - Line 53 there decides whether the grant is fresh for the round, from `GrantRound == Round &amp;&amp; !GrantCarried`.
   - Case: generation 1 records a grant at round 2. Generation 2 writes byte-identical escalation bytes at round 2, which is the F2 scenario itself.
   - `GrantedHardCap` now returns hardCap+1, so the grant counts as carried.
   - `GrantCarried` stays false and the fresh check at line 53 holds, so the grant reads as fresh.
   - The escalation facts, which the arbiter reads, therefore call the grant fresh while the cap treats it as carried. Any rule keyed on a fresh grant would then admit an action the cap refuses to back.
   - The fix covers the cap only; the review's own premise says the digest also decided `GrantCarried`. Neither `GrantCarried` nor the fresh check at line 53 was changed. Nothing in the context shows a test that covers the new path.
   - What I could not read is how line 53's result is used: I did not read the arbiter or the in-scope continue rules that consume it.

2. **LOW, F2: `RecordHardCapGrant` can now fail on a generation record it used not to read.**
   - Changed text: the new `readGenerationRecord(runDir)` call in `RecordHardCapGrant`, and the same read in `GrantedHardCap`.
   - A malformed generation record now makes the grant refuse with that error. In `GrantedHardCap` it is returned alongside an unraised cap, which `grantedHardCap` turns into a Warn.
   - Before the change the cap path never read that file.
   - The other readers of that file already hit the same failure, so I rate this LOW.

I found nothing wrong with the F1 prose or the F3 comment: the added wording matches the F2 behaviour, and the old-grant and no-generation-record cases fall back to the digest as intended.

**Calls made**
- `grep -rn "GrantCarried" internal --include=*.go`, excluding tests. I ran it because my context did not show where the fact is computed and consumed.

No throwaway repositories created.
