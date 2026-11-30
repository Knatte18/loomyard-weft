# Card 5 — junction-and-scratch-rules

**Create:**
- `plan:internal/fabriccore#JunctionFacts` -> `type JunctionFacts struct`
- `plan:internal/fabriccore#JunctionStep` -> `type JunctionStep string`
- `plan:internal/fabriccore#JunctionKeep` -> `const JunctionKeep JunctionStep = "keep"`
- `plan:internal/fabriccore#JunctionCreate` -> `const JunctionCreate JunctionStep = "create"`
- `plan:internal/fabriccore#JunctionRepoint` -> `const JunctionRepoint JunctionStep = "repoint"`
- `plan:internal/fabriccore#JunctionAdopt` -> `const JunctionAdopt JunctionStep = "adopt"`
- `plan:internal/fabriccore#JunctionRemove` -> `const JunctionRemove JunctionStep = "remove"`
- `plan:internal/fabriccore#JudgeJunction` -> `func JudgeJunction(facts JunctionFacts) (step JunctionStep, stop string)`
- `plan:internal/fabriccore#JudgeJunctionRemoval` -> `func JudgeJunctionRemoval(facts JunctionFacts) (step JunctionStep, stop string)`
- `plan:internal/fabriccore#ScratchFacts` -> `type ScratchFacts struct`
- `plan:internal/fabriccore#ScratchStep` -> `type ScratchStep string`
- `plan:internal/fabriccore#ScratchNone` -> `const ScratchNone ScratchStep = "none"`
- `plan:internal/fabriccore#ScratchLink` -> `const ScratchLink ScratchStep = "link"`
- `plan:internal/fabriccore#ScratchRestoreTarget` -> `const ScratchRestoreTarget ScratchStep = "restore_target"`
- `plan:internal/fabriccore#ScratchAdoptDirectory` -> `const ScratchAdoptDirectory ScratchStep = "adopt_directory"`
- `plan:internal/fabriccore#ScratchLeave` -> `const ScratchLeave ScratchStep = "leave"`
- `plan:internal/fabriccore#JudgeScratchLink` -> `func JudgeScratchLink(facts ScratchFacts) (ScratchStep, string)`
- `plan:internal/fabriccore#ScratchLeaveText` -> `func ScratchLeaveText(link, target, shape string) string`
- `plan:internal/fabriccore#ScratchFailureText` -> `func ScratchFailureText(link, target, failedPath, detail string) string`
- `plan:internal/fabriccore#UnwireFacts` -> `type UnwireFacts struct`
- `plan:internal/fabriccore#UnwireVerdict` -> `func UnwireVerdict(facts UnwireFacts) fabriclayout.UnwireVerbResult`
- `plan:internal/fabriccore_test#TestJunctionRules` -> `func TestJunctionRules(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#seedLymJunction`
- `internal/fabricengine#unseedJunctionRecords`
- `internal/fabricengine#wireScratchLink`
- `internal/fabricengine#linkAbsentScratch`
- `internal/fabricengine#restoreScratchTarget`
- `internal/fabricengine#adoptScratchDirectory`
- `internal/fabricengine#createScratchLink`
- `internal/fabricengine#Unwire`
- `internal/fabricengine_test#TestWireJunctions_ScratchLink`
- `internal/fabricengine_test#TestUnwire_RemovesOnDiskJunctionsIncludingStale`

**Delete:**
- `internal/fabricengine#scratchLeave`
- `internal/fabricengine#scratchFailure`
- `internal/fabricengine#TestUnseedJunctionRecords_RemovesEveryHealthyJunction`
- `internal/fabricengine_test#TestUnwireJunctions_ReportsAndClearsEveryJunction`
- `internal/fabricengine_test#TestUnwireJunctions_AlreadyUnwiredIsNoOp`
- `internal/fabricengine/unwire_exclude_integration_test.go`
- `internal/fabricengine_test#TestUnwireVerbResult_HasNoGitignoreField`

**Uses:**
- `internal/fabriccore_test#checkVerdicts`
- `internal/fabricengine#adoptDotLymContent`
- `internal/fabricengine#removeLink`
- `internal/fabricengine#repointLink`

**Intent:** Move the decisions of `junction.go`, `scratchlink.go` and `unwire.go` into `internal/fabriccore`: what each junction and the scratch link need, and what an unwire reports (D2, D6).
The engine keeps every read and every effect, `destroy.go`'s gated removals and re-points among them (D4); messages, records and outcomes stay as today (D5).

**Junctions.**
`JunctionFacts` holds one junction's name, link and target paths and what the engine read of them: whether the link path is present, whether it is a link, whether the target resolves, the resolved target and link, and whether the name is `.lym`.
`JudgeJunction` is `seedLymJunction`'s branch, after the engine materialised the target:
an absent link is `JunctionCreate`; a present link whose target does not resolve stops with today's "weft directory does not exist at %s; cannot validate junction target"; a link resolving to the target is `JunctionKeep`, any other link `JunctionRepoint`; a real `.lym` is `JunctionAdopt`; any other real directory stops with today's "warp repo already contains a real %s at %s; it predates weft — move …, then re-run `lym fabric reconcile` to create the junction".
`JudgeJunctionRemoval` is `unseedJunctionRecords`' branch: an absent link is `JunctionKeep`; an unresolvable target, a non-link and a link to another target each stop with today's text; otherwise `JunctionRemove`.
A stop is today's whole message, which the engine returns as today's error, and not a `*Refusal`: several of these texts name no way forward, and a `*Refusal` must name one (`internal/fabriccore/answer.go`), so they stay errors as the overview's "Stops that name no way forward" decides.
The engine runs `fslink`'s `IsLink`, `PointsTo`, `EvalSymlinks` and `Lstat` as today (an `Lstat` error other than not-exist and an `IsLink` or `PointsTo` error are returned as today, before any rule), then the step's effect: `fslink.CreateDirLink`, `repointLink`, `adoptDotLymContent` or `removeLink`, each recorded as today.

**Scratch link.**
`ScratchFacts` holds the link and target, whether the exclude write failed with its detail and the exclude path, whether the warp index tracks the link, whether an entry stands at the link, whether it is a link and its raw target, whether it is a directory, whether the target exists, and whether the weft worktree is present.
`JudgeScratchLink` is `wireScratchLink`'s order: a failed exclude write leaves today's "scratch exclude not written at …" text; a tracked link leaves today's tracked text; no entry links it (`ScratchLink`), or does nothing without the weft worktree; a link to another target leaves it as `a link to another target`; a link to the target restores a missing target (`ScratchRestoreTarget`) or does nothing; a regular file leaves it as `a regular file`; a directory with the target present leaves it as `a real directory while the target … already exists`; otherwise `ScratchAdoptDirectory`, or nothing without the weft worktree.
`ScratchLeaveText` and `ScratchFailureText` are today's `scratchLeave` and `scratchFailure` texts, the failure taking the error's text; the engine's read and effect failures, with the rename and link failures' own texts, stay the engine's and call `ScratchFailureText` where they call `scratchFailure` today.
`scratchBeforeLinkHook` keeps firing just before each link is made.

**Unwire.**
`UnwireFacts` holds `Applied`, the junction names removed (or, on a dry run, scanned), whether the exclude changed, and whether the weft worktree and its `_lym` are present.
`UnwireVerdict` builds today's result: `GitExclude` "reverted" or "unchanged", `WeftContent` "not_present" when either is absent and "preserved" otherwise.
`Unwire` keeps its reads, its stat errors and its call of `UnwireJunctions` or the dry `unseedGitExclude`, and returns the verdict.

**Tests.**
`TestJunctionRules` (tier0, parallel) has a row for each step and each refusal of `JudgeJunction` and `JudgeJunctionRemoval`, each step and leave of `JudgeScratchLink` in its order (failed exclude first, tracked before the entry read, no weft worktree), and `UnwireVerdict` for an applied and a dry run, a removed and absent weft worktree and a missing `_lym`.
It adds about 0.05 seconds to a tier0 run.

`TestWireJunctions_ScratchLink` keeps the rows that pin an effect on disk: an absent entry linked, a correct link kept, a missing target restored and a real directory adopted; its leave-shape rows (regular file, link elsewhere, directory with the target present, tracked) are held by the scratch rows.
`TestUnwire_RemovesOnDiskJunctionsIncludingStale` is the verb's mutation test: it asserts its printed mutation entries as a literal list, written against today's code (D4, D5).
`WireJunctionsWith` is no verb of its own: its link, exclude and scratch entries are pinned in the literal mutation lists of the add (card 8) and the checkout (card 9), the verbs that wire.

Deleted, with what holds each:
`TestUnseedJunctionRecords_RemovesEveryHealthyJunction`: the removal rows and `TestUnwire_RemovesOnDiskJunctionsIncludingStale`.
`TestUnwireJunctions_ReportsAndClearsEveryJunction` and `TestUnwireJunctions_AlreadyUnwiredIsNoOp`: near repeats of `TestUnwire_RemovesOnDiskJunctionsIncludingStale` and `TestUnwire_NeverWiredWarpIsIdempotentNoOp` one call lower.
`TestUnwireJunctions_ExcludeLineFollowsTheSiblingWalk`, the only test of `unwire_exclude_integration_test.go`, which goes with it: card 4's strip rows and `TestUnwire_LeavesSiblingWorktreeUndirtied`, which runs the same sibling walk.
`TestUnwireVerbResult_HasNoGitignoreField`: guards no rule; the verdict rows pin the result's fields.
Kept, each alone guarding a rule: `TestUnseedJunctionRecords_AccumulatesBeforeAbort` and `TestRemoveJunctionRecords_ContinuesPastFailure` (each loop's abort or continue contract), `TestWireJunctions_RepairsCorruptedJunctions` (the re-point through `destroy.go`), `TestWireJunctions_RefusesRealWarpDirectory`, the `TestDotLymJunction_*` adoption tests (the merge on disk), `TestScratchLink_SubpathAnchor`, `TestReconcile_ScratchLink` and `TestRemove_UnlinksScratchLinkBeforeWorktreeRemoval`.

`internal/fabriccore/doc.go` gains: the rules of what each junction and the scratch link need, which junction removals refuse, and what an unwire reports.

**ImpactSummary:** the junction, scratch-link and unwire decisions move to the core with their callers in the same three engine files; messages and mutation entries are unchanged, and five tests repeating one rule at two levels go.

**Commit:** 5: fabric: move the junction, scratch link and unwire rules into fabriccore
