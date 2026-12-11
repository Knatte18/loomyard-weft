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
