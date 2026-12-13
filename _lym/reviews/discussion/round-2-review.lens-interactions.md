```yaml
lens: interactions
outcome: reported
```

Restating my task: the interactions lens. I checked the pairs of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Pairs checked:**
- D1–D2 (the retention gates the daily attempt): held.
- D1–D5 (the origin retention gates the local drop; the cut is computed on the origin retention alone; the clamp to 36500 is shared): held.
- D1–D3 (the template comment's dating and idle-run loss match D3's committer-date cut and branch rule): held.
- D2–D3 (day rule against listing order and per-tag dating): held. A failed branch listing after the tag listing counts as "could not list" and is retried. A failed fetch ends the day with its tags kept, as both say.
- D2–D4 (the outcome counts deleted, kept and refused match D4's per-ref outcomes): held.
- D3–D4 (per-tag lease at the commit D3 read, verb batches, round cap): held. A moved tag and an already-deleted tag are both refused, and the scratch push under git 2.53.0 matches the Constraint.
- D3–D5 (same branch rule matched under any prefix; D5 drops only what origin lacks, so a D2 attempt that never ran drops nothing that origin still holds): held.
- D3–D6 (pushed-back stale copies are dated old and deleted again at the next attempt): held.
- D5–D6 (owed-tag and `CleanupRemoteWarp` pushes of a stale copy re-seed origin; today's rule then drops the local copy once origin holds it): held.
- D5 compaction rule against the D5 clone-check rule (same keep conditions; the removed-slug keep does not apply in clone): held.
- D4 guard against D5's local delete (`update-ref -d` through `gitexec`, no banned token): held.
- D4 guard criterion and Rationale against D4's mechanism and the existing allowlist: **broken** (finding 1).
- The Constraints (`CleanupRemoteWarp` keep, report leave condition, tag auto-following, lease git fact) against D3, D5 and D6: held.

**Findings:**

1. **BLOCKING, design**, `_lym/discussion/decision-record.md` D4 (the paragraph after "The destructive guard in `cmd/lym/destructiveguard_test.go`…"), its Rationale, and the D4 guard criterion under `## Acceptance criteria`.
   - **Summary:** D4 adds a token-scoped exemption for `housekeeping.go`, but the existing whole-file allowlist rows stay as they are. The scan returns before any token check for an allowlisted file, so every such file, `destroy.go` and `boltsquash.go` included, may call the new delete with nothing flagging it.
   - **What this breaks:**
     - The Rationale's bound, "housekeeping is the one file that may call the operation", is false.
     - The criterion "fails on the new delete token in any `internal/fabricengine` file but `housekeeping.go`" cannot hold.
     - The Review bullet for `PATTERN-fabric-boundary` repeats the same claim.
   - **Fix:** D4 should either have the scan check the new token even in whole-file allowlisted files, or restate the bound and the criterion to name those files as also exempt.
   - **Evidence:** `cmd/lym/destructiveguard_test.go:87-118` (whole-file `scankit.Entry` rows) and `:217-219` (`if allow.Allowed(f.Rel) { return }` before the token loop).

Tool calls: none; every check used code already in the inherited context. Throwaway repositories created: none.
