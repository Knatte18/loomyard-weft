```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end under the walkthrough lens.

**Walkthrough list**
- **D1.** Case: the key is unset, then set to `-3`, then `40000`. Both off values gate D2 and D5, and 40000 is lowered to 36500. Purpose met.
- **D2.** Case: retention on, root owned here, no pause. The listing succeeds and the one by-SHA fetch fails. The attempt ends the UTC day with its undated tags counted as kept, and the outcome is logged and recorded as an event. A branch listing that fails after the tag listing counts as unlisted, so the attempt is retried hourly. Purpose met.
- **D3.** Case: a two-repository hub. Origin holds `archive/x/&lt;sha&gt;`, whose commit only origin has and whose date is past the cut, and no `*x-weft` branch. `remoteTagsUnder` lists it, the by-SHA fetch dates it, the branch listing shows no records branch ending in `x`, and the tag is selected. Purpose met.
- **D4 delete.** Case: a batch of three tags in a one-repository namespace.
  - Each request is queued with refspec `:refs/lym/tags/archive/...` and a lease. An empty source skips `ResolveSHA` (pushround.go:194).
  - `shownRef` keeps the full namespaced name, which matches git's line.
  - `pushBatch` answers the arrowless deleted ref as nil and each stale-info ref with its own GitError (pushround.go:264-276), as I saw in the handler's scratch run under git 2.53.0.
  - The round cap splits a larger queue across pushes.
  - Purpose met.
- **D4 guard.** Case: a later edit puts the new delete token in `internal/fabricengine/boltsquash.go`, or in `destroy.go`. The walk reaches `allow.Allowed(f.Rel)` and returns before the token loop (destructiveguard_test.go:217-219), so the scan never sees the token. Purpose not met; see finding 1.
- **D5 local drop.** Case: removal of slug A runs `SeamPairHandOver` → `housekeepStores` → `compactStore` on the records store.
  - Tag B is past the origin cut, origin lacks it, and B's child still holds B's teardown lock. The lock probe keeps it.
  - Tag C is past the cut, origin lacks it, and C has no record, no lock and no branch. It is dropped.
  - Today's `dropExpiredArchiveTags` returns when nothing is past the *local* retention (housekeeping.go:199-202). D5 computes its own cut, which reaches the tags anyway.
  - Purpose met.
- **D5 clone count.** Case: a local `archive/x/&lt;sha&gt;` past the origin cut that origin no longer advertises. It is taken out of the tag tips, so `CountCommits` stops counting it and the existing-hub refusal no longer names it. Purpose met.
- **D6.** Case: a teardown of slug x on a machine that has not compacted pushes back stale `archive/x/*` copies. The next D3 attempt deletes them, since x's records branch is gone by then. Purpose met.

**Findings**

1. **BLOCKING · design** · `_lym/discussion/decision-record.md:107-113` (D4 guard and Rationale), also `:203` (D4 guard criterion) and `:217-218` (PATTERN-fabric-boundary Review bullet)
   - **Summary:** The token-scoped exemption does not make D4's bound true. D4 claims housekeeping is "the one file that may call the operation" inside `internal/fabricengine`. In fact every whole-file allowlisted file is also exempt from the new token, so the criterion "fails on the new delete token in any `internal/fabricengine` file but `housekeeping.go`" cannot hold. Those files are `destroy.go`, `boltsquash.go` and the other `destructiveGuardAllowlist` rows.
   - **Evidence:**
     - `cmd/lym/destructiveguard_test.go:217-219`: `if allow.Allowed(f.Rel) { return }` runs before the banned-token loop at :221-227.
     - `:87-118`: the allowlist holds whole-file `scankit.Entry{Key, Why}` rows.
     - D4 adds a token row for housekeeping only and leaves the existing rows whole-file.
   - **Fix direction:** D4 makes the new token scanned in every file, allowlisted ones included, with housekeeping's token row the only exemption. Or it restates the bound and the criterion to exclude the whole-file allowlisted files. The fabric-boundary Review bullet changes to match.

No other step's input differed from what the previous step produced.

Tool calls: none. I created no throwaway repository.
