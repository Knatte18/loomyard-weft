```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or fixes that broke before or guards something critical, find the test that pins it, and flag narrow tests the diff adds.

**Per critical behaviour, the test that pins it**

- None. The diff adds or fixes no behaviour.
  - With comments and whitespace stripped, every changed `.go` file reads the same at base `80ad1442` and at HEAD. The only two differences the strip reported are artefacts: end-of-line comments holding quotes, at `internal/fabricengine/clone.go` `CloneResult.Anchor` and `internal/fabricengine/junction.go` `Name`.
  - Directive and marker comment lines are unchanged.
  - No `_test.go` file is in the diff, so it adds no narrow test and loosens no assertion. The `git diff --name-only` over the range lists no `_test.go` under `internal/fabricengine`, and outside it only `PATTERN.md`, `docs/overview.md` and the `pattern/` files changed.
- The one test-adjacent coupling still holds: the `//testtiming:keep` marker at `cmd/lym/destructiveguard_test.go:251` says doc.go names `TestMutationRecord_FabricengineProductionSource` as its guard, and HEAD `internal/fabricengine/doc.go:85` still names it.

**Findings**

None.

**Tool calls**

None made: the manifest's stripped-code comparison, the directive comparison and the changed-file list covered the procedure.

No throwaway repository created.
