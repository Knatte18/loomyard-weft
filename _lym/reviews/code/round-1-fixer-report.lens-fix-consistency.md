```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round's change set.

1. **MEDIUM**, `internal/fabricengine/scratchlink_integration_test.go` header and the commit `357410ad6` trailer for `TestScratchLink_SubpathAnchor`.
   - The header still says the file "pins that nothing of the step lands at the repository root at a subpath anchor", but nothing there asserts that now.
   - The deleted `TestScratchLink_SubpathAnchor` was the one that asserted no root `.scratch`, no `/.scratch` exclude line, and that Unwire keeps the subpath link and its line.
   - The remaining `backend` cases (`AbsentRootLinked`, `RealDirectoryAdoptedIntoTheTarget`, `TrackedContentIsLeftAndReported`) assert only the anchor path, and the unwire case that keeps the link runs at anchor `.`.
   - The trailer's "the wiring and unwire cases hold the adoption and the kept link" is therefore untrue for a subpath anchor.
   - Either restore a small assertion (root `.scratch` absent and no `/.scratch` line in a `backend` case) or correct the header.

2. **LOW**, `internal/fabricengine/shortnamebinding_clone_integration_test.go` header.
   - It still says "A fresh bind needs --shortname", but `TestCloneHub_FreshBindWithoutShortnameRefuses` is deleted.
   - It also says helpers are reused from `warpbinding_clone_integration_test.go`. The only one used from there, `noProbeResidueInParent`, went with that test.

3. **LOW**, helpers left with parts nothing uses after the deletions:
   - `requireRemoteLeftover` in `add_remoteleftover_integration_test.go` still returns `*ErrRemoteLeftover` "and returns it", but its only reader (`TestAdd_WarpLeftoverRefusedAtPreflight`) is gone.
   - `memberAddOptions(parent, beam)` in `hubworkspace_integration_test.go` now has one call, `("b", false)`.
   - The lease table's `wantRecordsAfter` value `""` in `clone_singlerepo_integration_test.go`, documented as "for absent", has no row left.

Not a finding: `docs/benchmarks/test-redundancy.md` and the files under `docs/research/` still name deleted tests, but they are records of past measurements.

Tool calls:
- `git grep` for deleted names (failed on a pathspec): my context had no repo-wide search for them.
- `sed`/`grep` over test file headers, helper uses and `createHub` references: several headers were only seen before my edits or in part.
- `git grep` for deleted names, rerun, and for "repository root": the first search failed.
