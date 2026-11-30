# Card 4 — code-tip-settle-core

**Create:**
- `plan:internal/fabriccore#CodeTipTransition` -> `type CodeTipTransition struct`
- `plan:internal/fabriccore#CodeTipSettleFacts` -> `type CodeTipSettleFacts struct`
- `plan:internal/fabriccore#FieldCodeTipTransitions` -> `const FieldCodeTipTransitions Field = "code_tip_transitions"`
- `plan:internal/fabriccore#FieldCodeTipStatus` -> `const FieldCodeTipStatus Field = "code_tip_status"`
- `plan:internal/fabriccore#CodeTipSettleRule` -> `func CodeTipSettleRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#CodeTipSettleVerdict` -> `func CodeTipSettleVerdict(snapshot Snapshot) (returned bool, stop string)`
- `plan:internal/fabriccore_test#TestCodeTipSettle` -> `func TestCodeTipSettle(t *testing.T)`
- `plan:internal/shedengine_test#TestUpstreamRunUnfinished` -> `func TestUpstreamRunUnfinished(t *testing.T)`
- `plan:internal/fabricengine_test#TestRunRecordVerbs_RefuseAnUnsuppliedSeam` -> `func TestRunRecordVerbs_RefuseAnUnsuppliedSeam(t *testing.T)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore#ActionCommit`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#ReturnToPreviousTransition`
- `internal/fabricengine#UpstreamRunUnfinished`
- `plan:internal/shedengine_test#TestReturnToPreviousTransition`
- `internal/fabricengine_test#TestAnchorChange`

**Delete:**
- `internal/fabricengine#statusAtCommit`
- `internal/fabricengine_test#TestReturnToPreviousTransition`
- `internal/fabricengine_test#plantTwoTransitions`

**Uses:**
- `internal/fabriccore#RefuseUnsupplied`
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabricengine#showFile`
- `internal/fabricengine#trailerValue`
- `internal/fabricengine#SetStatusCodec`
- `internal/fabricengine_test#newPairFixture`
- `internal/shedengine_test#newTakeoverHub`
- `internal/shedengine_test#writeShedStatus`
- `plan:internal/shedengine_test#plantTransitions`

**Intent:** Move the code-tip settle's rules into `internal/fabriccore` and cut `codetipsettle.go` and `upstreamrun.go` off `internal/shedengine` and `internal/shedrun` (D2, D3, D13, Delivers).

**The rule.** `CodeTipSettleRule` drives `ReturnToPreviousTransition` through `runRule`:

1. With no phase read, it asks `PhasePreLock` for `FieldSeams`, then refuses through `RefuseUnsupplied(snapshot, SeamRunRecordPaths, SeamRunLocks, SeamStatusCodec)`.
   That is the refusal of an unset required seam before any fetch (D13).
   It now comes before the records store's namespace refusal, which today's code makes first: a process lacking a seam and holding a broken namespace meets the seam refusal, and once its seams are installed, the namespace refusal.
2. It asks `PhaseOrigin` for `FieldCodeTipTransitions`.
   The engine reads it as today: the records store's namespace (`originNamespaceAt`, whose error is returned as today), the fetch, origin's upstream tip and its first-parent log.
   It fills `CodeTipSettleFacts.Transitions` with the commits whose `Run-Transition` trailer names the slug, newest first, each a `CodeTipTransition` of `SHA` and `WarpSHA` (the commit's `Warp-SHA` trailer, empty when it has none); it stops after two, as today, and a branch with no upstream leaves `HasUpstream` false.
3. Fewer than two transitions, or no upstream, answer nothing: the verdict is not returned, with no stop.
   A previous transition (the second) with an empty `WarpSHA` answers nothing with the stop `the previous transition <sha> of "<slug>" names no code tip`.
4. Otherwise it asks `PhaseOrigin` for `FieldCodeTipStatus`: the engine reads the status bytes at the previous transition through `treeAnchor` and `RunRecordPaths.TreeStatusRel`, setting `StatusFound`.
   Not found answers nothing with the stop `the previous transition <sha> of "<slug>" holds no status record`.
5. Otherwise it lists `ActionSeamCall` with `Seam: "status_rewind"`, then `ActionCommit` with `Paths` the status path relative to the anchor and `SHA` the previous transition's code tip.
   A failed action ends the list (D3); after the commit is done the flow is done.

`ActionCommit`'s comment, which names the fields the kind reads, gains `SHA`: when set, the code tip the commit's `Warp-SHA` trailer names.
`Snapshot` gains a `CodeTipSettle CodeTipSettleFacts` field, which holds `Slug`, `HasUpstream`, `Transitions`, `StatusRead`, `StatusFound`, `Status` (the bytes) and `StatusRel`.

`CodeTipSettleVerdict` returns `returned` true only when the commit action is done, and the stop text of steps 3 and 4.
`ReturnToPreviousTransition` keeps its signature, doc comment and every error text:
the seam-call runner passes the bytes, `RunRecordPaths.StatusFile(pair, slug)` and `RunLocks.StatusLock(pair, slug)` to `StatusCodec.Rewind`, wrapping its `parseErr` as today's `parse the status of %q at %s: %w`, with the previous transition's SHA, and its `writeErr` as `write the status of %q as the previous transition left it: %w`;
the commit runner builds today's message with `appendWarpSHATrailer` and `appendTrailerLine` and calls `CommitAnchoredPaths`, returning today's `already equals the previous transition's` error when nothing was committed.
A stop becomes the returned error with its text unchanged.
`statusAtCommit` goes, and with it the file's imports of `internal/shedengine` and `internal/shedrun`.

**The upstream run.** `UpstreamRunUnfinished` first refuses a process lacking `SeamRunRecordPaths` or `SeamStatusCodec` through `refuseUnsuppliedSeams`, then reads the status path through `RunRecordPaths.TreeStatusRel(pair.WorktreeName)` and asks `StatusCodec.Unfinished` for the verdict (Delivers: "upstreamrun's done verdict asked of the seam's decoder").
Its read, its `parse %s at %s in %s` wording around the codec's error, and its no-record answer stay as today; the file drops both shed imports.

**Tests.**
`TestCodeTipSettle` (tier0, parallel) walks `CodeTipSettleRule` through `checkFlow` with rows:
the seams read first; an unsupplied seam refused, naming the three seams;
the transitions asked next; no upstream and one transition each ending with nothing returned;
a previous transition with no code tip ending with that stop; the status asked next; no status ending with that stop;
the seam call then the commit listed in that order; a failed seam call ending the list with nothing returned; a done commit reporting returned.
It adds about 0.05 seconds to a tier0 run.

`TestRunRecordVerbs_RefuseAnUnsuppliedSeam` (tier1, sequential: it unsets a process-global seam, so it calls no `t.Parallel`) is the engine test of the refusals this part adds.
It builds its pair through `newPairFixture` first, then unsets the status codec through `fabricengine.SetStatusCodec(nil)` and puts the installed one back before it returns, as D13's sequential rule asks.
Its rows: `UpstreamRunUnfinished` returns the refusal naming `status_codec`;
`ReturnToPreviousTransition` returns the refusal naming `status_codec`, with nothing fetched or committed.
That row first moves origin's records branch from a second checkout, then asserts after the refused call that the pair's records worktree still names the old tip at `refs/remotes/origin/<records branch>` and at its local branch, so a refusal placed after the fetch would fail it.
Card 5 adds its pull row.
It adds nothing to a tier0 run.

`TestReturnToPreviousTransition` in `internal/fabricengine` is deleted with its helper `plantTwoTransitions`, whose only caller it is, and with them every `internal/shedengine` and `internal/shedrun` use of `internal/fabricengine/codetipsettle_integration_test.go`, which drops both imports.
Its rules are rows of `TestCodeTipSettle`, and its flow rows move to the `internal/shedengine` test card 1 created, since the flow's outcome rests on shed's codec (D13).
That test gains three rows over the hub `newTakeoverHub` builds, each planting its transitions through `plantTransitions`:
`CommitsThePreviousTransitionsStatusAndNamesItsTipNotThePairsCodeHead` and `AGivenUpTipStaysOffOriginWhenTheOwingMachineHandsOver`, carrying the assertions of the two deleted subtests of the same names;
and `ASecondReturnThatCommitsNothingSaysSo`, which calls `ReturnToPreviousTransition` twice with nothing pushed between and requires the second to fail with an error holding `already equals the previous transition's`.
The deleted `ARecordsBranchWithOneTransitionReturnsFalseAndCommitsNothing` subtest has its rule in `TestCodeTipSettle`'s one-transition row and needs no successor.
The `ReturnToPreviousTransition` row of `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs` stays: it alone pins the namespace refusal before the fetch.

The flow's seam test is that `internal/shedengine` test and not an `internal/fabricengine` snapshot test: the flow's outcome rests on shed's codec, and D13 puts the seam test of such a flow in the supplying module's package, where fabric's snapshot is not visible.

`TestAnchorChange` drops its subtest `UpstreamRunUnfinished reads the status at the fetched upstream tip`, which writes shed status JSON by hand (D12).
Its three rows move to `TestUpstreamRunUnfinished`, a tier1 parallel test in `internal/shedengine`'s external tests over a hub from `newTakeoverHub`, writing each status through `writeShedStatus`: a checked-out unfinished status with a done upstream reads finished, a running upstream reads unfinished, an upstream with no status reads finished.

`internal/fabriccore/doc.go` gains a paragraph: the flow that returns a run to its previous transition refuses an unsupplied process, reads the transitions and the status at the previous one, and lists the rewind and its commit.

**ImpactSummary:** two fabricengine verbs keep their signatures and texts while their rule moves to a new core flow; one fabricengine test and helper go, one subtest moves to shedengine, and one sequential engine test reaches the new refusals; `ReturnToPreviousTransition`'s one caller is `battencli`'s give-up and `UpstreamRunUnfinished`'s is `fabriccli`'s anchor verb (`anchordeps.go`), both untouched, meeting the new refusal only in a process with no seams installed.

**Commit:** 4: fabric: move the code-tip settle into the core and cut its shed imports
