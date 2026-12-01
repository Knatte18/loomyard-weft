# Card 3 — anchor-rules

**Create:**
- `plan:internal/fabriccore#EmptyMarkerMessage` -> `func EmptyMarkerMessage(markerName, markerPath, weftPath string, committedHoldsAnchor bool) string`
- `plan:internal/fabriccore#ShallowestHolder` -> `func ShallowestHolder(dirs, names []string) (holder string, found bool)`
- `plan:internal/fabriccore#FieldAnchorTaken` -> `const FieldAnchorTaken Field = "anchor_taken"`
- `plan:internal/fabriccore#FieldAnchorBase` -> `const FieldAnchorBase Field = "anchor_base"`
- `plan:internal/fabriccore#AnchorStopFacts` -> `type AnchorStopFacts struct`
- `plan:internal/fabriccore#WeftAnchorStop` -> `func WeftAnchorStop(facts AnchorStopFacts) (wantAnchor string, stop bool, next Field)`
- `plan:internal/fabriccore#DropLocalAnchorChangeMessage` -> `func DropLocalAnchorChangeMessage(slug, want string) string`
- `plan:internal/fabriccore#UpstreamAnchorStopWords` -> `func UpstreamAnchorStopWords(slug, want, verbDir string) (reason, wayForward string)`
- `plan:internal/fabriccore#AnchorSegmentRefusal` -> `func AnchorSegmentRefusal(anchor, segment, prefix string, reserved []string, isLink bool) string`
- `plan:internal/fabriccore#UnsettledMoveSource` -> `func UnsettledMoveSource(porcelain, markerName string) (contentPaths []string, markerChanged bool)`
- `plan:internal/fabriccore#UnsettledMoveSourceMessage` -> `func UnsettledMoveSourceMessage(slug, anchor, weftPath, markerName string, contentPaths []string, markerChanged bool) string`
- `plan:internal/fabriccore#MoveRecordWayForward` -> `func MoveRecordWayForward(slug string, record fabriclayout.MoveRecord, lockHeld, holderLive bool) string`
- `plan:internal/fabriccore#StartingMoveStop` -> `func StartingMoveStop(slug string) string`
- `plan:internal/fabriccore_test#TestAnchorRules` -> `func TestAnchorRules(t *testing.T)`

**Edit:**
- `internal/fabricengine#refuseEmptyOwnMarker`
- `internal/fabricengine#treeAnchor`
- `internal/fabricengine#weftAnchorStop`
- `internal/fabricengine#refuseDropLocalAnchorChange`
- `internal/fabricengine#upstreamAnchorStop`
- `internal/fabricengine#validateAnchorTarget`
- `internal/fabricengine#refuseUnsettledMoveSource`
- `internal/fabricengine#MoveInProgress`
- `internal/fabricengine#heldMoveRefusal`
- `internal/fabricengine_test#TestTreeAnchor`
- `internal/fabricengine/doc.go`
- `internal/fabriccore/doc.go`

**Delete:**
- `internal/fabricengine#startingMoveStop`
- `internal/fabricengine_test#TestMoveInProgress`

**Uses:**
- `internal/fabriclayout#MoveRecord`

**Intent:**
The rules of the anchor marker, of the anchor stop, of an anchor target and of the move record move into a new `internal/fabriccore/anchor.go`.
Each engine function above keeps its signature, since many verbs call it, and now reads the facts the rule needs and asks the core; every message keeps today's text byte for byte (D5), and each stays a plain error as today, not a `*fabriccore.Refusal`, because `outcomeClassOf` would class a `Refusal` returned from an action runner as refused instead of failed.
The core takes the marker file name as an argument, since it cannot import `internal/lymcwd`.

- `EmptyMarkerMessage` words the refusal of a blank own marker: restore the committed marker when the committed one holds an anchor, otherwise write the anchor or `"."` and commit it.
  `refuseEmptyOwnMarker` keeps its read of the file and of `HEAD:<marker>` and returns `errors.New` of the message.
- `ShallowestHolder` is `treeAnchor`'s choice over a tree's directory list: the shallowest directory holding one of the wired names, `"."` for the root, a tie at one depth going to the byte-wise smaller path, not found when none holds one.
  `treeAnchor` keeps the committed-marker read and its `lymcwd.ValidateAnchorRel` check, and lists the directories only when no marker holds an anchor, as today.
- `WeftAnchorStop` is `weftAnchorStop`'s decision as a phased rule over `AnchorStopFacts` (head, upstream and base anchors, whether the taken commits and the base were read, how many commits head lacks, and reset):
  equal anchors never stop; with reset any difference stops wanting upstream's anchor; otherwise it names `FieldAnchorTaken` as the next read, then answers no stop when upstream adds nothing, names `FieldAnchorBase` next, and wants upstream's anchor when head's equals the base's and head's otherwise.
  `weftAnchorStop` runs exactly the reads the rule names, so it reads no more of git than today.
- `DropLocalAnchorChangeMessage` and `UpstreamAnchorStopWords` word the two stops, which keep naming `lym fabric anchor <slug> --set <anchor>`.
- `AnchorSegmentRefusal` judges one segment of a target: a reserved name refuses before a link at that prefix, and a segment that is neither answers empty.
  `validateAnchorTarget` keeps today's loop: for each segment in order it reads `fslink.IsLink` of that prefix, returns an inspect error as today, asks the core for that segment and stops at the first refusal, so no later prefix is read and the same error wins as today.
  `requireTrackedAnchorDir` and the real-wired-name check stay engine reads.
- `UnsettledMoveSource` parses the porcelain listing `refuseUnsettledMoveSource` reads, skipping the source record a rename or copy record is followed by, and splits the marker from the content paths; `UnsettledMoveSourceMessage` words the refusal, content first.
- `MoveRecordWayForward` words `MoveInProgress`'s answer from the record, whether the move lock is held and whether the record names the live holder:
  a held lock with a live holder is a change in progress naming the process; a held lock without one is a change still starting; a free lock is an interrupted change naming the re-run.
  `StartingMoveStop` words the stop for a change still starting, and `heldMoveRefusal` and `MoveInProgress` call it in place of the deleted engine helper.
  `MoveInProgress` keeps the lock probe and the liveness read.

Tests.
`TestAnchorRules` is a tier0 table in `internal/fabriccore`, adding about 0.1 seconds to one `tier0` run, with rows for each branch above:
both empty-marker wordings; the holder choice (root holder, the smaller path winning a tie, the shallower winning, none found);
each stop row (equal anchors, reset with a difference, upstream adding nothing, the base read and both wanted anchors, and the next field named before each read);
both stop wordings; a reserved segment, a link segment, a segment both reserved and a link (the reserved name refuses), and a clean segment answering empty;
the porcelain parse with a rename record, the marker alone and content alone, and both wordings;
and the three move-record answers and the starting stop, which are the rows of the deleted `TestMoveInProgress`.
`TestMoveRecord_ReadAndRemove` stays, since it holds the record file's read and removal.
`TestTreeAnchor` keeps only the rows that need a committed tree: a committed marker wins, a blank marker counts as none, and an unusable marker is an error naming it; its holder rows go to the core table.
`TestCheckout_RefusesAnotherAnchor` and `TestReconcile_RefusesEmptyAnchorMarkerInsteadOfWiringAtTheRoot` keep their rows unchanged: they alone hold that checkout's and reconcile's readers reach the empty-marker and move-record stops on a real hub, which the core rows' wording does not.
`TestDropLocal`'s table of a records branch and origin's tip at different anchors keeps its three rows unchanged.
`LocalWeftAheadWithAReAnchorNotYetPushed` is the one row whose upstream adds no commits, so only `reset=true` stops it:
it alone pins that `refuseDropLocalAnchorChange` passes reset, which the core's reset row cannot, since that row tests the rule and not the engine's argument.
`OriginsTipCarriesAnotherMarker` holds that the refusal comes before any tag or move on a real pair, and `OwnMarkerEmpty` holds that `refuseDropLocalAnchorChange` reads the empty own marker first.
`internal/fabriccore/doc.go` gains the anchor rules' paragraph and `internal/fabricengine/doc.go`'s anchor paragraphs point at them.

**ImpactSummary:** nine engine functions keep their signatures and bodies shrink to reads plus a core call, so their callers across add, checkout, pull, push, reconcile, origin reconcile and destroy stay unchanged; `TestTreeAnchor` loses rows the core table now holds and `TestMoveInProgress` goes.

**Commit:** 3: fabric: move the anchor marker, anchor stop, target and move record rules into the core
