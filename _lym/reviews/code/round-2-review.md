---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The OldLayout row now builds each rewritten commit with commit-tree in h.RecordsBare and points the tag there with update-ref, so the store lacks both origin commits, HasCommit reports false and the --refmap= fetch runs. The empty tree is written into the bare repository alone. The row keeps the 1-commit assertion, which fails at 2 if the fetch is dropped, since CommitTree then fails on the missing origin commit. It also compares for-each-ref refs/heads refs/remotes in the store before and after the reset call. The row passed under tier1."
  - id: F2
    status: resolved
    answer: "flatProfile now returns (flat, mixed). ReinterpretFlatProfiles flags a mixed profile with the editor way forward and continues before the replacement branch, so its recipe blocks are kept. TestReinterpretFlatProfiles carries the proposed null-module-block row, expecting the file unchanged and one profiles.light line. The row passed under tier1."
  - id: F3
    status: resolved
    answer: "The comment above the RefuseHubWithoutBolt call in runReconcile now reads that a killed clone or the old layout leaves a hub without its Bolt repository. The split into two sentences in place of the proposed single line keeps the meaning."
---

All three round-1 findings are fixed in the code, and this round raises no new finding.

## Evidence

- `lym gate test --tier 0 --tier 1` over `internal/runprofile`, `internal/fabriccli`, `internal/configreg`, `internal/fabricengine`, `internal/configengine` and `internal/lymdirs` passed: 909 tests passed and none failed.
  The run log shows `TestCommand_HubWithoutItsBoltNamesTheResetClone/OldLayout` and every `TestReinterpretFlatProfiles` row passing, including the new mixed-profile row.
- Focus 1: in `internal/fabriccli/reconcile_missingbolt_integration_test.go`, the rewritten commits and the empty tree exist only in `h.RecordsBare`.
  The `TwoRepository` builder pushes `--all` first, so their parent, the store's HEAD, is in origin.
  `tagsOriginLacksByTree` therefore takes the fetch branch.
  The refs of `refs/heads` and `refs/remotes` are compared before and after the reset call.
- Focus 2: `flatProfile` counts a mapping and a non-mapping at module depth separately.
  A profile holding both is flagged as mixed and kept whole.
  Only a profile with no mapping at module depth is treated as flat, matching the old template's shape at `2ec54353e^:internal/runprofile/template.yaml`.
- Focus 3: `internal/fabriccli/fabric.go` in `runReconcile` names both causes above the `RefuseHubWithoutBolt` call.

## Rejected

- A flat profile whose module block holds a nested mapping key would read as mixed and get the mixed line's way forward.
  The old template held only scalar keys under each module, the reported hub's profiles were of that shape, and such a profile is kept rather than replaced, so no data is lost.
  This is not a BLOCKING defect on a changed hunk, so this incremental round does not raise it.
