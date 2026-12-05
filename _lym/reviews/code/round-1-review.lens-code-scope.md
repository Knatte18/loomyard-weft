```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to the board entry's Goal points and finds requested work the diff does not build.

**Decisions** (the record has no `## Decisions` headings and no `Added after Discussion` entries, so these are the Goal points under `## Idea`):
- **G1:** when no board directory is found, tell an old-layout hub (a `_board` directory and no `_bolt`) apart from other cases, and name its way forward: `lym fabric clone --reset <weft-url>`, or moving the hub aside and cloning again.
- **G2:** the hub reconcile carries an old-shape profile in `profiles.yaml` over to the per-recipe shape, or flags it with its fix.
- **G3:** in the dirtiness check of `lym fabric clone --reset`, a local tag counts as pushed when origin holds a tag of the same name and the same tree.

**Per change:**
- **C1** – `internal/configengine/layers.go` gains `Dirs.NoBoard`; `internal/configengine/config.go` (`missingBaseError`) adds the NoBoard case; `internal/configengine/doc.go` is updated. Traces to G1. The doc edit is forced by C1.
- **C2** – `internal/fabricengine/junctionnames.go`: `ConfigDirs` sets NoBoard from `oldLayoutWayForward`. Traces to G1. The config refusal names both the `--reset` clone and the move aside, as G1 asks.
- **C3** – `internal/fabricengine/clone.go:243-333`: `oldLayoutHub`, `oldLayoutCause`, the split-out `hubReplacementClone`, and `RefuseHubWithoutBolt` naming the old layout as its cause. Traces to G1:
  - The `lym fabric reconcile` refusal is a refusal over a hub with no board directory, so telling the old layout apart there is part of G1.
  - Splitting out `hubReplacementClone` is forced, because both refusals spell the same replacement clone.
  - The file-header edit at line 216 is forced.
- **C4** – `internal/lymdirs/dirs.go` gains `OldLayoutBoardDirName`; `internal/lymdirs/doc.go` is updated. Forced by C2 and C3, since `PATTERN-lym-files` puts the directory name in `lymdirs`.
- **C5** – `internal/runprofile/reinterpret.go` adds `PerRecipeBlocksReinterpretationID`, `ReinterpretFlatProfiles` and `flatProfile`, and edits its file header. `internal/runprofile/doc.go` is updated. `internal/configreg/configreg.go:62` registers the reinterpretation. Traces to G2. Replacing a flat profile the template names and flagging it, and flagging an unnamed one with its hand fix, both fall under "carry … over … or flag it with its fix".
- **C6** – `internal/runprofile/reinterpret_test.go` (`TestReinterpretFlatProfiles`) and `internal/configreg/configreg_test.go:74-76` (the new order). Forced by C5.
- **C7** – `internal/fabricengine/clone.go:337-417`: `countCommitsOriginLacks` gains the tag-tree rule, `tagsOriginLacksByTree`, `sameTree` and `tagRefPrefix`. Traces to G3.
- **C8** – `internal/fabricengine/remoterefslock_test.go:454` adds an allowlist entry. Forced by C7's unlocked fetch.
- **C9** – `internal/fabriccli/reconcile_missingbolt_integration_test.go`: the `OldLayout` row, the `TwoRepository` builder pulled into a shared closure, and the rewritten-tag check. Forced by C1–C3 (G1) and C7 (G3). Sharing the builder serves the new row and loosens nothing.

**Per decision:**
- **G1:** C1, C2 and C3, with C4 and C9 forced.
- **G2:** C5, with C6 forced.
- **G3:** C7, with C8 and C9 forced.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point has a change that builds it.

**Tool calls:** none. I made no throwaway repositories.
