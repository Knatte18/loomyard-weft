```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-3 changes agree with the surrounding parts of the decision record and support log (fix-consistency lens).

1. LOW — the Scope line in the decision record, "the replay losses `Bolt.Push` and `Bolt.PushRecorded` return", disagrees with the rewritten D9 bullet.
   - Summary: Scope still commits to a return value, while D9 now leaves the carrier open.
   - Evidence: D9 now says "the plan writer picks whether the return types or the `Mutations` record the callers pass carries them". Scope (around line 24) was left as it was.
   - What would fix it: word Scope so it matches D9's choice.

2. LOW — the new gap bound in D6 ("twice the longer of `idleCeiling` … and the probe interval") is a new default chosen in auto mode, and the support log does not record it.
   - Summary: the support log's Question ledger has no entry for it, and its Review rounds list stops at Round 2.
   - Evidence: the decision record's Auto-mode assumptions say "Every default, placement and release rule in D3, D6, D7 and D8 is an auto-pick; the support log's Question ledger records each with its reason." Support-log lines 90–107 have no Round 3 line and no question entry for the gap bound.
   - Note: D6's full-left change and D9's fourth caller (`pullBoltForCatchUp`) also have no Round 3 line, which the earlier rounds each got.

No throwaway repositories created.

Tool calls:
- `grep` of `_lym/discussion/support-log.md` for the changed terms. My context did not hold the support log.
- `grep` of the support log for D6, D9, held and replay, because the first search found nothing.
- `Read` of support-log lines 80–108, for the full Review rounds and Question ledger sections.
