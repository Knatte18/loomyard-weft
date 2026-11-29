# Card 7 — integrate-rule

**Create:**
- `plan:internal/fabriccore#IntegrateChangeVerdict` -> `type IntegrateChangeVerdict string`
- `plan:internal/fabriccore#JudgeIntegrateChange` -> `func JudgeIntegrateChange(current, oldBlob, newBlob string) IntegrateChangeVerdict`
- `plan:internal/fabriccore#IntegrateSkipsCommit` -> `func IntegrateSkipsCommit(paths []string, marker string) bool`
- `plan:internal/fabriccore#IntegrateConflictText` -> `func IntegrateConflictText(weftPath, sha, head, target string, conflicts []string) string`
- `plan:internal/fabriccore_test#TestIntegrateRules` -> `func TestIntegrateRules(t *testing.T)`

**Edit:**
- `internal/fabricengine#integrateBuild.replay`
- `internal/fabricengine_test#TestIntegrateWeft`

**Delete:**
- `internal/fabricengine#integrateConflict`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#ErrIntegrateConflict`
- `internal/fabricengine#moveUnderAnchor`
- `internal/fabricengine#IntegrateWeftForTest`

**Intent:** Move the replay decisions of the weft integration into `internal/fabriccore`'s new `integrate.go`. Those decisions are which commits are skipped, how each changed path is carried, and the wording of a conflict stop. The temporary-index build stays in the engine (D3).

`IntegrateSkipsCommit` is true when a commit's changed paths hold the marker file, whose name the engine passes as `lymcwd.AnchorFileName`, since the core imports no `lymcwd`.
`JudgeIntegrateChange` answers "held" when the build already holds the new blob, "apply" when it still holds the old one, and "conflict" otherwise.
`IntegrateConflictText` is today's message after the `ErrIntegrateConflict` prefix, the slug read from the worktree's base name through `fabriclayout.WeftWarpSlug` as today.
`integrateBuild.replay` asks the three and wraps the text with `%w` of `ErrIntegrateConflict`, so `errors.Is` and every string stay (D5).
`moveUnderAnchor`, `anchorJoin` and `isZeroBlob` stay in the engine, since the anchor move's files call `anchorJoin` too (D9).

Test, `internal/fabriccore`'s new `integrate_test.go`, tier0, about 0.05 seconds added to one tier0 run:
- `TestIntegrateRules` has the three change answers, a deletion's empty blob, a marker commit skipped and one not, and the conflict text for a pair worktree and for a non-pair path.

`TestIntegrateWeft` deletes one row:
- `A local commit that changed the marker is skipped`, held by `TestIntegrateRules`' skip rows.

It keeps the re-anchored, target-neither-side-names, markerless-parent, conflict and dirty rows.
They hold the reads of each commit's anchor, the re-root of `integrateBuild.reroot` (reached only by a target that is not the upstream's anchor), an unchanged weft after a stop, and the dirtiness gate.

**ImpactSummary:** One method of the integration build asks the core and one helper moves there; `integrateWeft`'s signature, errors and texts stay, so the anchor change is unaffected.
