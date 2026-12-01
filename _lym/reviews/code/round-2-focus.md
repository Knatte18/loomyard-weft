---
round: 2
focus:
  - "The account row's lifecycle per worktree slug: internal/battencli/wire.go (CreateWorktree, its fresh and keep-row branches, top.Add, refuseHeldMember, reconcileTaskPair) and internal/battencli/accountpick.go. After a refusal or crash at each step between adding the pair and resolving its account, can a resume keep a row left by an earlier worktree of the same slug?"
  - "internal/adoptcli/foreground.go, both the pair loop and takeOverRuns: does each account refusal name a step that leads out from the state the adopt stopped in, and is a moved run's account resolved afresh when its pair is already local? Does a test in internal/adoptcli reach each refusal?"
  - "internal/beamcli/dobbydeps.go, the LandNotice and RunWatch.Level seams and any other caller of hubgeom.TaskSettingChain on the dobby tick: how many times is board.json read per tick, and can a seam use a board reading from an earlier tick or an empty one?"
  - "internal/boardcli/accountlisting.go and internal/boardengine/listedaccount.go: does resolving an account per listed entry (shuttleengines.AccountKeeper and the engine constructor behind it, hubgeom.IsPrime, pairIsBeam) write anything or cost a read-only listing more than it should?"
  - "internal/boardengine/render.go and the README it renders: does each task's, note's and plain project's own account value appear in the shape the decision record asks for, and do boardengine/doc.go and docs/reference/claude-accounts.md describe that shape?"
---
