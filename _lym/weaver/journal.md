## Batch 01-chain-committer-identity, attempt 1

Cards 1, 3, 4 and 6 are committed and the batch gate passed.
ChainCommit field order in both structs is now Authored, CommitterName, CommitterEmail, Committed, Message;
FirstParentChain's git format order is %an %ae %cn %ce %at %ct %B.
ImportChain commits equal to the originals (same tree, parents, identities, UTC dates, message) get the originals' SHAs
when the source dates were UTC; the test relies on that.
The gate's cold fixer reflowed over-long comment lines (lint comments, 120-char limit) after each gate run,
so keep comment lines under 120 characters.

Reads:
- `internal/gitrepo/firstparentreads.go` lines 20-80: ChainCommit, chainFieldCount and FirstParentChain, the git format and field parsing.
- `internal/gitrepo/gitrepo.go` lines 84-113: The checked runners run, runChecked, runCheckedStdin, runCheckedEnv and runCheckedWithin.
- `internal/fabricengine/boltrealign.go` lines 80-107: realignBolt and replayOrRealignBolt; realignBolt is the one mover every realign shares.
- `internal/fabricengine/housekeeping.go`: Store housekeeping; expireRealignedReflogs sits before runAutoGC.
- `internal/fabricengine/broadreconcile_test.go` lines 275-335: The RealignsTheBoardOntoASquashedOriginAndReplaysItsOwnCommit subtest.
- `internal/hubevents/event.go` lines 40-66: The const block of the dobby's event kinds, now ending with KindBoltSquash.

## Batch 02-squash-fold-rule, attempt 1

Card 2 is committed and the card gate passed.
Action gained Chain and KeptTip for the import; the push reuses SHA (new tip) and Expect (read tip).
ActionBoltSquashImport's Chain is SquashedChain's output past the kept prefix, and KeptTip is the last kept SHA, empty with none kept.
BoltSquashEnd has fields Outcome (string consts BoltSquashSquashed, BoltSquashNothingToFold, BoltSquashLeaseRefused,
BoltSquashRefused, BoltSquashFailed), Plan and Err; a squashed end's Err holds the closing pull's error or skip.
The rule asks four fields, FieldBoltSquashTips, FieldBoltSquashChain, FieldBoltSquashNewTip and FieldBoltSquashRebuilt,
all in PhaseUnderLock; BoltSquashFacts holds SkipGit, SkipPush, SwitchKey, Now, BoardPath and a read flag and error per field.
The rule and verdict share one unexported walk, boltSquashFlow, so they cannot disagree.
The new action kinds have no runner in fabricengine yet; the engine card adds them to runners.go.
The gate's cold fixer reflows over-long comment lines, so keep comment lines under 120 characters.

Reads:
- `internal/fabriccore/boltsquashday.go`: ChainCommit, EffectiveDays, SquashTrailer and ChainFoldsDay, now with the fold plan, SquashedChain and CheckSquashedChain
- `internal/fabriccore/boltsquash.go`: the squash verb's rule, verdict, facts, action kinds, fields and wording
- `internal/fabriccore/boltpull.go` lines 78-171: BoltPullRule and BoltPullVerdict, the model for a rule and verdict over ranKind
- `internal/fabriccore/hubpull.go` lines 20-26: ActionBoardPull, which the squash lists for its first and closing pull

## Batch 05-bolt-squash-verb, attempt 1

Card 5 is committed and the card gate passed.
Bolt.Squash starts runRule with an empty UnderLock phase request, not BoltSquashRule(Snapshot{}):
the rule's first answer on an empty snapshot lists the owed push with no board path, so the request publishes the facts first.
Hooks reach the runners through runEnv.squash, set from Bolt.squash, since runBoardPull-style runners build a fresh Bolt.
The import runner produces the new tip in Produced.Commit, and the FieldBoltSquashNewTip reader takes it from snapshot.Outcomes.
builderCallCap rose 64 to 66: hubforge.NewOneRepoHub and hubforge.CloneSecond in the flow test.
The gate's cold fixer changed gitrepo.ExpireUnreachableReflog (card 3) to pass --rewrite:
without it a kept reflog entry still named a dropped predecessor as its old value, and rev-list --reflog listed it.
The flow test's expiry check lists replaced commits only a reflog holds: in the two-repository layout the second clone's
main-weft branch is cut from the board, so the oldest reference commits stay reachable from a ref; the card's "none of" is narrowed.
The test pulls the first clone before it commits, so the dated commits push without a replay that re-stamps their dates.
The test's base is noon UTC today, not time.Now(), so no commit crosses a UTC day edge.
The board branch's KindRemoteBranchUpdated entry has Target origin/<branch> and Detail the new tip.

Reads:
- `internal/fabricengine/bolt.go` lines 24-32: the Bolt struct and NewBolt; Pull at 257-281 and runPull at 301-343 are what the closing pull and boltPullRead build on
- `internal/fabricengine/runners.go` lines 24-131: runnerRegistry init and the runEnv struct that carries the squash hooks
- `internal/fabricengine/executor.go` lines 180-218: outcomeClassOf, where the lease rejection class sits before the push rejection
- `internal/fabricengine/boltsquash.go`: the squash verb, its result types, field reads and three runners
- `internal/fabricengine/broadsquash_test.go`: the two-layout flow test, boardChain and commitFileAt

## Batch 07-dobby-daily-squash, attempt 1

Card 7 is committed and the card gate passed (tier0 and guards; the cold fixer only re-split two comments).
boltSquashOutcome carries report, err and started, so finishBoltSquash takes the attempt's UTC day from started.
DoneDay and OutcomeDay are date strings (time.DateOnly, UTC); nil Enabled, Owner or PauseCovers read as off, not elsewhere, not paused.
The event what reads "board squash: <outcome>; folded <value> (<n> commits), ...; old tip X; new tip Y; error: text".
No Go comment names the switch key in full, to stay clear of the key-name rule; docs/overview.md names fabric.bolt_squash.
Hub wiring of Deps.BoltSquash for the prime's dobby is not done by this card; loop.go is now 993 lines, under the 1000 cap.

Reads:
- `internal/dobbyengine/cachetrim.go`: the build cache trim job this card's job mirrors: due check, goroutine, outcome channel
- `internal/dobbyengine/loop.go` lines 56-280: Deps with the seams Owner and PauseCovers, and the daemon struct's trim fields; tick at ~870-990 and the binary check in loop
- `internal/dobbyengine/cachetrim_test.go`: newCacheTrimHarness, the model for the squash test harness
- `internal/dobbyengine/events.go` lines 14-30: EventRecorder and daemon.recordEvent

## Batch 08-squash-switch-wiring, attempt 1

Cards 8 and 9 are committed and the card gate and the batch gate passed.
fabric.bolt_squash is Config.BoltSquash, CrossPair, shipped false in template.yaml.
hubBoltSquash(prime, geom) sits in dobbyprime.go; its Squash maps the verb's result field for field
and appends the result's Losses through boardengine.AppendReplayLosses.
dobbydeps.go gained no line: deps.BoltSquash joined the existing prime-only assignment line.
PATTERN-bolt-squash.md is new, and PATTERN-fabric-boundary changed in PATTERN.md and its background file.
The board note weft-archive-tag-expiry (kind note, label enhancement) is filed.

Reads:
- `internal/fabricengine/config.go`: Config, the key constants and ConfigSpec with its Categories map.
- `internal/beamcli/dobbyprime.go`: The prime-only seams, hubCacheTrim among them, and the file header naming them.
- `internal/beamcli/dobbydeps.go` lines 655-668: The prime-only assignment block of hubDobbyDepsStarting.
- `internal/fabricengine/boltsquash.go` lines 20-115: BoltSquashOutcome, BoltSquashResult and Bolt.Squash.
- `internal/dobbyengine/boltsquash.go` lines 33-58: BoltSquashDeps and BoltSquashReport, which the beamcli seam fills.
