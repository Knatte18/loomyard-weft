```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set.

**Findings whose set was left unchecked:** none.

1. **LOW**: `internal/gitrepo/doc.go`, the F12 sentence, and its twin in `internal/gitrepo/broadrig_test.go`.
   - F12 narrowed `doc.go` to "the package's shared scratch repositories and remotes".
   - The rig's own header was left saying "builds the scratch repositories and remotes of the package's tests".
   - That is the same overstatement, since `gogit_test.go`, `treepack_integration_test.go` and the tree stream flow init their own.

2. **LOW**: `docs/benchmarks/test-cut-landing-fabric.md`, the fabriccli part of "Deleted tests", against the F2 rows.
   - The `TestRemover, remaining rows` line reads "the gate exemption around the call order and the settling's wiring".
   - `TestRemover` now also holds `ReconcileErrorRefusesWithNoTeardown` and `LocalReadErrorRefusesWithNoTeardown`, which this list of kept checks omits.
   - The line above it says the deleted "reconcile error" row is held by the `TestRemoveVerdict` rows. Those pin only the choice, and the no-teardown check is back in `TestRemover`.

3. **LOW**: `internal/fabriccli/remove_test.go`, the file header, against the F2 rows.
   - It lists the gate exemption, the teardown request and the settling of a pair already gone.
   - It does not mention that a refused read stops the removal before the teardown, which the file now pins.

Tool calls (5), no throwaway repositories created:
- Grep for `pull_test`, `ancestry_integration_test`, `TestPull`, `TestAheadBehind` and `RemoveOriginUnreachable`: the post-edit references across code and docs were not in context.
- Grep for sibling "proves nothing" comments and "stand-ins went" claims: the twins of F10 and F5 were not in context.
- Test functions in the two landingshed files and the record's mentions of them: the F11 set was not in context.
- The record's full kept-test sentence and the `broadrig_test.go` header: neither was in context.
- The `removeverdict.go` file header: only the lower span had been read.
