```yaml
lens: fix-consistency
outcome: reported
```

**Findings**

1. **LOW** — `internal/websterengine/rebaseline.go:140-144` (`rebaselineBatches` doc) and `:219-221` (`Rebaseline` doc), the text beside the new `UnmetDependency` guard.
   - The new guard refuses when a kept card depends on a tail card. Neither doc comment lists it.
   - The `Rebaseline` doc says it "refuses, wrapping ErrRebaselineCardSetChanged, when a begun batch's card set changed". The `rebaselineBatches` doc says only that the result is "asserted with CheckBatchOrder".
   - The guard's refusal wraps `ErrRebaselineCardSetChanged` without a card-set change, so the stated refusal conditions are now incomplete.
   - Evidence: the new loop at `rebaseline.go:202-206`. The `ErrBatchOrder` wording at `rebaseline_test.go:152` ("A tail whose order breaks a dependency refuses with ErrBatchOrder") still holds for a tail-to-tail edge, but no comment mentions the kept-to-tail case.
   - The test's doc comment above `TestRebaseline_CardSet` is also unchanged and does not mention the new row.

2. **LOW** — `internal/websterengine/rebaseline_test.go:483`, the harness condition the fixer edited.
   - The default want-text now applies only when `wantText` is empty. A future row with `wantErr = ErrRebaselineCardSetChanged` and a `wantText` that omits the fresh-restart text silently loses that check.
   - Today's rows are unaffected, since every other row with a `wantText` also sets `step`.
   - The new row compensates by listing the fresh-restart text itself.

No inconsistencies found in the F2 and F3 edits:
- `implementer-spec.md` now matches the template (`wide` is `dag`-batched).
- The summary line matches `autoRebaseline`.
- `partition.go:47`, `doc.go:31` and `webster-spec.md:24` speak of recorded-partition stability and stay true.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep` for `ErrBatchOrder`, "never regroups" and "cost profile" in `internal/websterengine`, `internal/webstercli`, `docs` and `contracts`, to find twin text my context lacked.
