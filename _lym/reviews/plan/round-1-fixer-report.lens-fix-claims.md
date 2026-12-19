```yaml
lens: fix-claims
outcome: reported
```

fix-claims: checking the claims in the fixer's added or rewritten plan text against the code at HEAD.

**Findings**

- **LOW: `18-cli-reset-flow`, the new numbered host-run setup list.**
  - "In this order, as `newHostResetFixture` and `TestResetForTent_MovesOnlyTheOwnBranch` do" is not the order the code uses. `newHostResetFixture` does the commits, pushes and `state.json` first (`internal/webstercli/hostreset_test.go:64-84`), then replaces `HOME` (`:94-97`). `ApproveTenter` comes after the whole fixture (`:153-155`). The card puts the pushes and `state.json` last, after the approval. Only the `InstallTenter`-before-`HOME` order is a real constraint.
  - The list also leaves out the batch's report, which the fixture writes with `runplan.WriteReport` (`:86-92`) and which a `report-head` reset reads.

No other false claim found. I checked these:

- The batcher checks in card 10.
- The ratchet wording in card 15.
- `ExecuteIn` and the stencil seeding in card 16.
- The `LoadConfig` messages and the list-path set in card 20.
- The step numbers and D3 figure in card 22.
- The test counts and names in card 19.

**Tool calls**

- `grep` over `internal/hubforge`, `fabriclayout.StencilsDir` and `batcher.Named`: my context lacked what a rig hub holds for batcher config and stencils.
- `sed` over `internal/hubforge/template.go` (build and copy checks): my context lacked whether a `Build` that writes stencils into the board checkout is rejected. It is not, since the build checks only the board's HEAD.

I created no throwaway repository.
