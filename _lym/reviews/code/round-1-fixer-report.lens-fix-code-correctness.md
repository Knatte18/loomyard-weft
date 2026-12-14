```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

**F-A. MEDIUM. The `parseMetadata` halves of F6 and F7 have no test that fails with the defect in place.**

- Changed text in `internal/rustimpact/workspace.go`:
  - the loop appending `target.SrcPath` to `claims` (F7);
  - `name, ok := dependency.Name, isMember[dependency.Name]` (F6).
- F7: `derive_test.go`'s `AFileClaimedUnderAnotherMember_SelectsBoth` hand-builds `nested`'s claim `crates/tools/shared/x.rs`. It covers only `owners`. With the `workspace.go` loop deleted, which is the reviewed defect, it still passes.
- F6: a path-only edge, the reviewed defect, fails no test. `cargoWorkspace()` in `workspace_integration_test.go` has only path dependencies and no target outside a member's directory. It also skips on a machine with no cargo.
- A break in either silently under-selects crates, so the gate passes code it never tested. That meets the rubric's bar for a missing test.
- A tier0 test feeding literal metadata JSON to `parseMetadata` through an `export_test.go` would run on this machine and cover both, plus the `version` tag.

The rest checked out against concrete inputs:

- `keptPaths`, at both the worktree root and a `buildRoot` subdirectory.
- `owners`, with exact and directory claims.
- The dependency branch: a path to a non-member, and a member's own name as a registry dependency.
- The `name@version` specs.
- `flagDiffOnlyNarrowing` and its two callers.

The search found no test or doc still expecting `--package=<name>` or the old way-forward wording.

Calls made:

- One `grep` for `--package=` and the old way-forward text across tests and docs, because my context had only searched non-test files for `--package=`.
