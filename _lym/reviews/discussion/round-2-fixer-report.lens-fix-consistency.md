```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens. I checked whether the change set agrees with the sibling decisions, criteria and cross-references it touches or depends on.

**1. MEDIUM — the D2 reclaim exclusion contradicts D2's own entry rule.**
- Changed text: D2's new paragraph "The dead-holder name reclaim in `reclaimDeadNameLocked` … is no candidate: … its decision rows run only at tier2, in `TestAddStrand_ReclaimsADeadHoldersName`".
- Problem: D2 opens with "Each decision that a test now proves only through a real tmux server … is pulled into a pure function with a tier0 table test".
- The reason the fix gives for excluding the reclaim is that its rows run only at tier2. That is the condition D2's opening sentence names for making it a candidate.
- The Constraints line "A rule moves only when it can be a function of read values" also does not exclude it. Engine liveness and pane age are reads, the same kind of reads the generation classification makes, and D2 handles those through "staged pure functions, one per read".
- So D2 now both requires and refuses the reclaim's extraction. The fix needs to state an exception to the opening rule, or give a reason that fits it.

**2. LOW — the generation pin is no longer tied to D5's per-verb-family set.**
- Changed text: "the generation classification: the tier0 test of `adoptPaneGenerationLocked` taken from `internal/reedengine/generation_test.go` …".
- Problem: D2 line 51, which the fix left unchanged, still says "Each extraction's calls are pinned by a tier0 test of D5's per-verb-family set".
- The acceptance criterion at decision-record.md:324 allows tier0 test functions only from D5's per-verb-family tests, D6's kept tier0 tests, the D2 and D3 tables, the existing pure-function tables and the source-scanning tests.
- The old bullet named family 4. The new one names no family, so a reader cannot tell whether the test folds into family 4's tier0 test or stays as a standalone test, which the criterion would forbid.

**3. LOW — the `pruneWindowGroups` change has a twin left in D5.**
- Changed text: the candidate line "`pruneWindowGroups` … makes no tmux call …, so it gets a table only", and the deleted pin bullet "pruneWindowGroups: family 1's test, …".
- Problem: D5 still says "That test asserts, in order, the tmux calls of every verb whose decision D2 extracts".
- `pruneWindowGroups` is still a D2 candidate, so that sentence still requires family 1's tier0 test to assert the strand verbs' and resume's call sequences for its sake. The edit to D2 means that duty no longer exists, and D5 was not narrowed to match.

**4. LOW — D4's site list and boot-write sentence do not match.**
- Changed text: "The sites: … `-g destroy-unattached` and `-s exit-unattached` in `internal/reedengine/tmuxconf.go`."
- Problem: the boot-write sentence just above names the `-g` writes as `remain-on-exit`, `mouse` and the status-format, bar and bindings options. It does not include `destroy-unattached`, which the site list now names.
- The reverse gap also holds: the status-format, bar and bindings `-g` options and the `tmux.conf` claim `-s` get no site.

No other drift found:
- The D7 bullets match D6 Recovery's orphan steps and the CLI lifecycle sibling-down clause, and the hub-of-its-own wording agrees with D4's down rule.
- The D6 logger state matches D5's new serial sentence.
- The acceptance tmux bullet now names the pane-listing path, as D2's rationale does.
- The support log has no stale "Open risks" reference that the fix affects: support-log.md:65 is a round-1 history line.

I created no throwaway repositories.

Tool calls:
- One grep of support-log.md and decision-record.md for Open risks, reclaim, `pruneWindowGroups`, per-verb-family and generation references. My context showed only the edits, not the post-edit line numbers or the support log.
