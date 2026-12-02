```yaml
lens: fix-affected-set
outcome: reported
```

No findings from the affected-set rerun, apart from one stale doc line the review never named, which I report as LOW. The code is covered, and F3 has no other site.

**F1, sites of the kept-to-tail guard.** Production callers of `batcher.UnmetDependency` are `internal/runplan/pending.go:58` (the weaver path) and the new guard at `internal/websterengine/rebaseline.go:203`. The only other path that groups a tail after kept batches is `rebaselineBatches`, and the guard sits before its tail batching. `ExecutionBatches` (`internal/websterengine/partition.go:62`) only maps a recorded partition by id, which is the recorded set, so it needs no guard. No site is missed.

**F2, stale "wide is a cost profile" text.**

- LOW, `tools/sandbox/SANDBOX-WEBSTER-SUITE.md:7`: it says "(the `wide` cost profile by default)". After this change `wide` batches with `dag`, so this is a stale sibling of the spec sentence the fix rewrote. The grep also ran over `.md`, `.go` and `.yaml`, and this is the only other hit.

**F3, "never regroups" claims.** Three lines mention regrouping, and each is correct for its own subject, so none need a change:

- `contracts/specs/webster-spec.md:24`
- `internal/websterengine/doc.go:31`
- `internal/websterengine/partition.go:47`

They say a changed size source, estimate or start base never regroups cards mid-run. The review's false claim was only in the landing summary, which was fixed. `internal/batcher/config_test.go:572` already reads "wide groups by the dependency graph", which is consistent.

**Calls made (3 of 6):**
1. A `grep` for "wide … cost profile" phrasings across `.md`, `.go` and `.yaml`. My context held only the files the review named.
2. A `grep` for "never regroups" and "contiguous" claims. This is the F3 set search.
3. A `grep` for `UnmetDependency`, `CheckBatchOrder` and `rebaselineBatches` callers, plus a read of `internal/websterengine/partition.go:36-70`, which my context lacked. This is the F1 set search.

Throwaway repositories created: none.
