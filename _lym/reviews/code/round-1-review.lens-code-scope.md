```yaml
lens: code-scope
outcome: reported
```

code-scope lens: I traced each change in the diff to the decision that asks for it and checked each decision for the changes that build it.

**Decisions** (the board entry's `## Goal`, plus the one `Added after Discussion` entry)

| Decision | Changes that build it |
|---|---|
| G1. D1, D4, D5 for the four packages | C1, C2, C4, C5, C6 |
| G2. D3: second clones stay per test | Nothing needs a change. The diff leaves `CloneSecond` in place at `anchor_integration_test.go:287` and `hubpull_integration_test.go:95`, and `boltreplay` is untouched. C6 keeps `CloneSecond` in the pull test. |
| G3. D7 for the four packages | Measurement work, not a diff change. The change description carries the before and after figures and the per-test builds. |
| G4. D9: the study's outcome in final form | C7 |
| G5. Exports: no symbol | Met. Registrations and helpers stay in each package's own test files. beamcli's `export_test.go` aliases are test-file exports for its own external tests, not a production symbol. |
| A1. fabriccli's D7 target moves (parent) | C6 adds no fabriccli target work beyond the shared beam template. The change description names the per-test builds and the move. |

**Changes**

- **C1, battencli lifecycle, records and start-guard steps move onto `taskHub`.** This covers `taskHubSlug`, `onOwnTaskHub`, the per-row copies, the `task1` slugs, the `sharedHub` flag and the `newCommandRowFixture` signature and cleanup removal. Traces to G1 (D4, D5). The `sharedHub` flag, the fixture signature change and the doc-comment rewrite are edits that moving the steps forces.
- **C2, battencli `beamOnlyHub`, copied by beamfork and the start guard's refusal test.** Two copiers. Traces to G1 (D1, D4). Moving the copy ahead of `InstallReplay` is forced by `PATTERN-test-isolation`.
- **C3, battencli `hubtemplates` imports `fabricengine`.** Forced by C2.
- **C4, beamcli `beamHub`, `beamRunHub`, `taskHub`, the `export_test.go` aliases and the copier moves.** This includes `dobbytrace`'s reordering and the slug change in `dobbyrunwatch`. Traces to G1 (D1, D4, D5). Every registration has at least two copiers. `beamRunHub` has two: the two table rows at `ownerarchive_integration_test.go:43-44`. Removing the unused `fabricengine` imports is forced.
- **C5, boardengine templates.** This covers `reconcileTaskHub`, `reconcileTaskFinishedHub` and `pushedPairHub`. It also covers widening `addPublishedPair` to take `testing.TB`, extracting `publishReconcilePairs`, replacing `addPushedPair` with `pushedPairOf`, the per-scenario copies in `PairPushesAgainstOriginsBoard` and the reworded comments. Traces to G1 (D1, D4, D5). Each scenario taking its own copy is required by D5 and by the template's fixed slug. Removing the `fmt` import is forced.
- **C6, fabriccli `beamHub` with `beamPairSlug`, the `trackSubOnPrime` extraction, `newAnchorCLIBeamHub` and the pull test's move.** Traces to G1 (D1, D4). Two copiers. The `trackSubOnPrime` refactor is forced so that both anchor builders share the sub/ tracking.
- **C7, the research preamble and the README index entry.** Traces to G4 (D9). They name both part slugs, say the recommendation was acted on in all seven packages and that second clones are still built per test, leave the restructure to `batten-fabric-test-restructure`, and keep the `git-lookups-in-process` item. Preamble and index agree.
- **C8, commits `1dac1f05` (formatting) and `aa23a320` (one sentence per line).** Forced by C1 to C6.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built or needs no diff change. No `Pattern-Departure:` trailer is needed.

The places that still add pairs per test are not template candidates under D4's two-copy floor:
- beamcli: `dobbydeps` at lines 262, 690, 948 and 972, and `deps` at line 202, add no pair in their first lines.
- boardengine: `endedset` and `boltreplay` have no `AddPair`.

No throwaway repository was created.

Tool calls:
1. Read the table rows of `ownerarchive_integration_test.go` and the remaining per-test `CopyHub` sites in beamcli and boardengine. My context lacked the row count behind `beamRunHub`'s two-copy floor and whether those sites add pairs.
