# Card 4 — takeover-shed-cut

**Create:**
- `plan:internal/shedengine_test#TestRejectedRecordsPush_ReadsTheTakeover` -> `func TestRejectedRecordsPush_ReadsTheTakeover(t *testing.T)`
- `plan:internal/shedengine_test#TestOriginParentRunStatus_ReadsTheTakeover` -> `func TestOriginParentRunStatus_ReadsTheTakeover(t *testing.T)`
- `plan:internal/shedengine_test#plantShedTakeover` -> `func plantShedTakeover(t *testing.T, h *takeoverHub, worktree, slug string, entry shedengine.Takeover) string`
- `plan:internal/shedengine_test#pushRun` -> `func pushRun(t *testing.T, h *takeoverHub, worktree, runSlug string, here fabriclayout.MachineNames) error`

**Edit:**
- `internal/fabricengine#ReadUpstreamTakeover` -> `func ReadUpstreamTakeover(l *lymcwd.Location, weftPath, slug string) (entry fabriclayout.TakeoverEntry, found bool, err error)`
- `internal/fabricengine#OriginParentRunStatus` -> `func OriginParentRunStatus(prime *lymcwd.Location, slug, parent string) (status []byte, at string, found bool, err error)`
- `internal/fabricengine#OriginBattenStatus` -> `func OriginBattenStatus(prime *lymcwd.Location, slug string) (status []byte, at string, found bool, err error)`
- `internal/fabricengine#TakeoverError`
- `internal/fabricengine#HandOverRequest`
- `internal/fabricengine#takeoverStatusPatch`
- `internal/fabricengine#TakeOverRun`
- `internal/fabricengine#takeoverBranch.land` -> `func (b *takeoverBranch) land(rec *Mutations, req TakeOverRequest, entry fabriclayout.TakeoverEntry, retries *int) error`
- `internal/fabricengine#takeoverBranch.commitEntry` -> `func (b *takeoverBranch) commitEntry(rec *Mutations, slug string, entry fabriclayout.TakeoverEntry) error`
- `internal/fabricengine#takeoverBranch.rewriteOverOrigin` -> `func (b *takeoverBranch) rewriteOverOrigin(rec *Mutations, slug string, entry fabriclayout.TakeoverEntry) error`
- `internal/fabricengine#takeoverBranch.statusFile`
- `internal/fabricengine#takeoverStop`
- `internal/fabricengine#primeTakeovers`
- `internal/fabricengine#PushPairAnchored`
- `internal/fabricengine#coalescePushSides`
- `internal/fabricengine/doc.go`
- `pattern/PATTERN-run-fsm.md`
- `internal/adoptcli#hubDepsAs`
- `internal/pairteardown#HandOver` -> `func HandOver(prime *lymcwd.Location, slug string, entry fabriclayout.TakeoverEntry, push RunPush) error`
- `internal/pairteardown#HandOverOwnedElsewhere`
- `internal/pairteardown#PushRun`
- `internal/loomcli#runHandOver`
- `internal/adoptcli_test#TestAdoptIntegration_SecondCloneTakesOver`
- `internal/fabricengine_test#TestTakeOverRun`
- `internal/fabricengine_test#newTakeoverFixture`
- `internal/fabricengine_test#takeoverFixture.wantEntry`
- `internal/fabricengine_test#takeoverFixture.originTakeover`
- `internal/fabricengine_test#TestOriginRunStatus`
- `internal/fabricengine_test#TestHandOverTips`
- `internal/fabricengine_test#TestReturnToPreviousTransition`
- `internal/fabricengine_test#requireHandOverMark` -> `func requireHandOverMark(t *testing.T, d *divergedPair, entry fabriclayout.TakeoverEntry, want bool)`
- `internal/fabricengine_test#newDivergedPair` -> `func newDivergedPair(t *testing.T, slug string) *divergedPair`
- `internal/fabriccli_test#TestInstallRequiredSeams`

**Delete:**
- `internal/fabricengine#originStatusAtTip`
- `internal/fabricengine_test#TestRejectedRecordsPush_ReadsTheTakeover`
- `internal/fabricengine_test#plantTakeover`
- `internal/fabricengine_test#divergedPair.push`
- `internal/fabricengine_test#divergedPair.requireTakeoverError`
- `internal/fabricengine_test#divergedPair.requireBothSidesLanded`
- `internal/fabricengine_test#primeRunsAhead`
- `internal/fabricengine_test#newPrimeRunsAhead`
- `internal/fabricengine_test#newPrimeRunsAheadWithOrigin`
- `internal/fabricengine_test#primeRunsAhead.push`
- `internal/fabricengine_test#primeRunsAhead.originSubjects`
- `internal/fabricengine_test#primeRunsAhead.requireTakeoversError`

**Uses:**
- `plan:internal/fabriclayout#TakeoverEntry`
- `plan:internal/shedengine_test#takeoverHub`
- `plan:internal/shedengine_test#newTakeoverHub`
- `plan:internal/shedengine_test#writeShedStatus`
- `internal/fabricengine#StatusCodec`
- `internal/fabricengine#RunLocks`
- `internal/fabricengine#RunRecordPaths`
- `internal/fabricengine#SetRunRecordPaths`
- `internal/fabricengine#SetRunLocks`
- `internal/fabricengine#refuseUnsuppliedSeams`
- `internal/fabricengine#originStatusBytesAtTip`
- `internal/fabricengine#WriteHandOverMark`
- `internal/fabricengine#ListFailedPushes`
- `internal/fabricengine#IsPushOwed`
- `internal/fabricengine_test#divergedPair`
- `internal/fabricengine_test#divergedPair.requireNothingPushed`
- `internal/fabricengine_test#takeoverRunSlug`
- `internal/fabricengine_test#writeHandOverMark`
- `internal/fabricengine_test#takeoverFixture.request`
- `internal/fabricengine_test#takeoverFixture.requireNoEntryOnOrigin`
- `internal/fabricengine_test#plantTransition`
- `internal/shedengine#ParseStatusTolerant`
- `internal/shedengine#Status`
- `internal/testkit/boardkit#InstallReplay`
- `internal/hubforge#CopyHub`
- `internal/hubforge#AddPair`
- `plan:internal/fabriccore#JudgeTakeover`
- `internal/adoptcli/doc.go`
- `internal/pairteardown/doc.go`
- `internal/loomcli/doc.go`

**Intent:** Cut the `internal/shedengine` and `internal/shedrun` imports from the takeover, hand-over and status reads of `internal/fabricengine` (D13).
Move the takeover tests whose outcome rests on shed's codec to the shed module, and keep in fabric the tests of fabric's own git effects (D12, D13).

**The cut.**
`ReadUpstreamTakeover` reads the record's bytes through `originStatusBytesAtTip` and decodes the entry with the installed codec's `Takeover` decoder; it refuses, before any read, a process lacking the run-records paths or the status codec, through `refuseUnsuppliedSeams`.
`takeoverStop` and `primeTakeovers` take the entry as it comes, with card 3's copy gone.
`TakeoverError.Entry` and `HandOverRequest.Entry` become `fabriclayout.TakeoverEntry`; `TakeoverError.Error` and `HandOverTips` keep their texts, which read only the three fields.
`OriginParentRunStatus` and `OriginBattenStatus` keep their fetch and upstream read and return `originStatusBytesAtTip`'s bytes and found, so `originStatusAtTip` and its parse go.
Each also returns `at`, the record's place as today's parse error names it, `<path> at <tip> in <root>`: the record's tree path, the tip read and the records worktree.
This follows the parent's added entry "Origin record readers return the tree path so the printed parse error stays".
A bare tree path would leave the caller without the tip and the root that message prints, so `at` carries all three.
`takeoverStatusPatch` holds a `*fabriclayout.TakeoverEntry` under the same `takeover` key, still written with `state.WriteJSON`, which keeps every other key of the file (D13).
`takeoverBranch.statusFile` takes the status path from the installed run-records paths' `TreeStatusRel` and the lock from the installed run locks' `StatusLock`.
`TakeOverRun` refuses, before it takes any lock or fetches, a process lacking the run-records paths or the run locks.

A push reads the takeover only when its machine names are not zero (`retryWeftPush`), after its fetch.
So `PushPairAnchored` and `coalescePushSides`, which today refuse up front a process lacking the run-records paths, also name the status codec in that up-front refusal when the push's machine names are not zero.
A push with zero machine names keeps today's refusal set, and one with machine names refuses a missing codec up front, whether or not origin would reject it.
The bound stays the next sentences': only a process that leaves a seam unset meets it.
So a process lacking the codec refuses before any fetch, and a prime push never meets the refusal inside its takeover read, where `primePushTakeovers` would wrap it as `ErrTakeoverPassOwed` and leave the push owed.
These refusals reach only a process that leaves a seam unset (D5), and they skip nothing a supplied process does.

`internal/fabricengine/doc.go`'s sentence on the reads that still use `internal/shedrun` or `internal/shedengine` drops the takeover read and the parent and batten status reads, leaving a replay's Finalize check.
Its required-seams paragraph names the push's codec refusal.
`pattern/PATTERN-run-fsm.md`'s held-by line names `TestRejectedRecordsPush_ReadsTheTakeover` in `internal/shedengine`, beside `TestHandOverTips` in `internal/fabricengine` and `TestPushRun_HandsOverOnATakeover` in `internal/pairteardown` (D7).

**Callers.**
Each decodes the same bytes with the same parser, so its verdicts stay (D13):
- `hubDepsAs`'s `OriginRun` closure decodes with `shedengine.ParseStatusTolerant`, and `adoptDeps.OriginRun` keeps returning a `shedengine.Status`.
- `HandOver` and `HandOverOwnedElsewhere` decode `OriginBattenStatus`'s bytes the same way.
- Each caller wraps a parse error as `parse <at>: <error>` and keeps its own outer wrap around it, as today: `HandOver` and `HandOverOwnedElsewhere` keep "read its batten record on origin".
  So a record that does not parse prints today's text, `parse <path> at <tip> in <root>` inside the same outer message (D5).
- `HandOver` takes the entry as `fabriclayout.TakeoverEntry`.
  `PushRun` passes `TakeoverError.Entry` to it unchanged.
  `HandOverOwnedElsewhere` builds `fabriclayout.TakeoverEntry{Machine: owner}`, and `runHandOver` builds the entry it makes when origin holds none as one.
- `TestAdoptIntegration_SecondCloneTakesOver` reads the new type's fields, as before.
- `TestReturnToPreviousTransition`'s row `AGivenUpTipStaysOffOriginWhenTheOwingMachineHandsOver` builds its hand-over request's entry as a `fabriclayout.TakeoverEntry`, which also drops its `shedengine` use (D12).
- `internal/pairteardown`'s handover fixture keeps its `shedengine.Takeover`, which only plants shed's record and is compared by machine name.

**Tests moved to the shed module, tier1, in card 1's `internal/shedengine/takeoverrun_integration_test.go`.**
Their outcome rests on shed's codec, so their seam test lives in the supplying module, which runs the real adapter `internal/hubforge` installs (D13).
They build their hub through card 1's `newTakeoverHub` and write each status record with `writeShedStatus`, shed's own `Status` type through the `state.UpdateJSON` writer shed's persist uses.
`plantShedTakeover` commits a status record holding the entry on origin's records branch of a worktree and fetches it, returning origin's new tip.
`pushRun` runs `fabricengine.PushPairAnchored` for a pair, or the prime's records push, with the given machine names, after `boardkit.InstallReplay`.
Hand-over marks are written through `fabricengine.WriteHandOverMark`, and the absence of a failed push is read through `fabricengine.ListFailedPushes`.
An ended run is a done board entry on origin's board branch, committed through `internal/testkit/boardkit` as the fabric fixture's `endEntryOnOrigin` does.
No row spells a bare side token, and none uses a fabric test helper.
- `TestRejectedRecordsPush_ReadsTheTakeover`, with card 3's remaining rows, each naming the rule it alone guards:
  - the entry naming another machine stops the pair's push with a `*TakeoverError` and nothing pushed;
  - a mark naming the entry's machine stops it as handed over;
  - zero machine names leave the entry unread and the push lands, the one test of `retryWeftPush`'s zero-names guard;
  - a prime run taken over stops the prime push with a `*TakeoversError`;
  - a push naming another run still reads the taken-over run;
  - a handed-over run's commits are set aside and the others land;
  - a run origin ended and a run handed over are both set aside in one replay, the one row of their union;
  - a failed takeover read owes the push, with `IsPushOwed` true and nothing pushed or recorded.
  The fabric-only row `ARecordsWorktreeWithNoUpstreamReadsNoTakeover` stays in fabric, below.
- `TestOriginParentRunStatus_ReadsTheTakeover`: the found row of `TestOriginRunStatus`, decoding the bytes with `shedengine.ParseStatusTolerant` and asserting the entry.

**Tests that stay in fabric.**
- `TestTakeOverRun` stays in `internal/fabricengine`, tier1 and not parallel, since it sets the before-push hook and the pause gate.
  Its flow writes the entry and never decodes the record, so it tests fabric's git effects over bytes and paths (D13).
  `newTakeoverFixture` builds its hub first, then sets the run-records paths and the run locks through `SetRunRecordPaths` and `SetRunLocks` to a status path and lock in its own hub, putting back what was there before it returns (D13's sequential rule).
  It commits an opaque status record of fabric's choosing at that path, `{"kept":"as is"}`, in place of `statusJSON`'s shed-shaped bytes, so no shed data and no `shedrun` call is left in the file.
  The conflict row `ARebaseThatConflictsIsAbortedLeavesTheBranchAsItWasAndNamesTheRun` commits two different opaque records of fabric's choosing at the fixture's own status path, `{"kept":"local"}` for the local commit and `{"kept":"old"}` for origin's later commit, in place of `statusJSON("Local")` and `statusJSON("Old")`, so the replay still conflicts on that path.
  `takeoverFixture.wantEntry` and `takeoverFixture.originTakeover` build and read a `fabriclayout.TakeoverEntry`; `originTakeover` decodes the `takeover` key of the file's JSON with `encoding/json`, fabric's own type over bytes, and calls no codec.
  The rows stay as they are, with `TheLocalBranchesEndAtOriginsTips` folded into the first row.
  `AParentRecordsCommitOriginLacksIsArchivedAndKeptAcrossTheRetry` stays, the one test of the rule it alone guards: the parent's records commit origin lacks is archived under the root owner tag and replayed onto origin's new tip when the parent branch's push is retried.
  The first row also asserts the status file keeps its opaque key beside the entry.
- `TestOriginRunStatus` keeps its two not-found rows, which plant no record and assert found false over bytes.
  It gains the no-upstream row of `ReadUpstreamTakeover` moved from the rejected-push test.
- `TestHandOverTips` and `requireHandOverMark` take `fabriclayout.TakeoverEntry`.
- `newDivergedPair` no longer plants a takeover entry, which `HandOverTips` never reads.
  It plants an ordinary commit on origin's records branch, so the pair still diverges from origin with no shed data in fabric's tests (D12).
- The helpers that only the moved tests used are deleted.
- `TestInstallRequiredSeams` gains refusal rows, each asserting the seam named and nothing fetched, pushed or recorded:
  - `TakeOverRun` with the run locks unset, and with the run-records paths unset;
  - `ReadUpstreamTakeover` with the codec unset, and with the run-records paths unset;
  - `PushPairAnchored` and `CoalescePushRequest` with only the codec unset and non-zero machine names, refusing naming `status_codec` with origin unchanged and no owed push recorded.
  It also gains one adapter row: `ReadUpstreamTakeover` over a takeover entry shed's writer committed and pushed returns the entry.

Card 1's test passes unchanged, which shows the status file's bytes stay (D5).
This card adds no tier0 time.

**ImpactSummary:** Three exported reads and two exported types change their shed types to fabric's own, the parent and batten status reads also return the record's place, and two push verbs refuse a missing codec up front. The callers are `adoptcli`, `pairteardown` and `loomcli`, each decoding through shed, and fabricengine's production code no longer imports shed's packages for these reads.
