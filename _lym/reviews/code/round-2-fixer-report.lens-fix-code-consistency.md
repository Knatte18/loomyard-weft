```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Every finding's set was checked; the list of unchecked sets is empty.

- **F1's own sets:**
  - **Tests:** every test that wires the describer seams now sets `RunParent`. My grep for `PullRequestRecorded`/`fakeBeamDescribeDeps` found `describe_test.go:114`, `describe_test.go:644` and `loop_move_test.go:39`, and all three set it. `landnotice_test.go:141` sets no `BeamDescribe.Record`, so `describes()` stays false there whether or not `RunParent` is set.
  - **Wiring:** the one production site, `beamcli/dobbydeps.go`, sets `RunParent` in the same `geom.Slug != ""` block as `PullRequestRecorded`.
  - **Docs:** `doc.go`, the `Deps` field doc, the `countLandings` doc and the summary bullet agree with the code.
- **Out of scope:** `docs/overview.md:955` says a describer rewrites the description after each member landing, with no exception for a root-driven beam. That gap predates this fix and the fix doesn't change it. The change description records it.

Tool calls:
1. A grep over `internal/beamcli`, `dobbyengine/state.go`, `dobbyengine/loop.go`, `README.md` and `docs/*.md` for describer and landing claims. My context held none of the docs or wiring comments outside the files the fixer changed.

I created no throwaway repositories.
