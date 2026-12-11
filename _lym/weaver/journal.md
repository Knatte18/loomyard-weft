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
