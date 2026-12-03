The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/fabriccore/action.go:36: wrapped break: // ActionTakeoverEntryCommit writes the takeover entry Entry into the status record Paths[0] under the lock Lock,
internal/fabriccore/action.go:42: wrapped break: // Path, SHA (the tip the entry was committed onto), Ref (origin's tip), Commits and Paths,
internal/fabriccore/action.go:68: wrapped break: // A code worktree creates its branch under NewBranch: tracking origin's copy with Origin, at SHA when set,
internal/fabriccore/action.go:89: wrapped break: // With Slug it commits that pair's pending records instead: Slug, Ref, the pair's task branch, and Local,
internal/fabriccore/action.go:99: wrapped break: // The teardown seam produces Report, the teardown child and pair hand-over seams RemoteRan, RemoteHandedOff,
internal/fabriccore/action.go:184: wrapped break: // Fork is the worktree at whose layout a step building or undoing a new pair runs,
internal/fabriccore/action.go:211: wrapped break: // OwnedPairRecords is exactly the records branch of the pair's code branch CodeBranch,
internal/fabriccore/action.go:227: wrapped break: // DirtyUnlandedRemoteTip refuses origin's tip, leased by Expect, while it holds work no other ref holds
internal/fabriccore/action.go:320: line length: // Created reports that a forward ActionRecordsSwitch forked or adopted the records branch, even when its switch then failed.
internal/fabriccore/action.go:328: wrapped break: // LinksRemoved counts the links an ActionWorktreeRemove of a pair's code worktree swept,
internal/fabriccore/action.go:332: wrapped break: // BranchExists reports that an ActionWeftBranchResolve found the records branch,
internal/fabriccore/action.go:342: wrapped break: // RepointedDetail names the junctions an ActionJunctionWire of a pair re-pointed,
internal/fabriccore/action.go:348: wrapped break: // RemoteRan and RemoteHandedOff report that the ActionSeamCall of SeamTeardownChild ran the remote steps in process,
internal/fabriccore/add.go:55: wrapped break: // ActionAnchorRecord gives the adopted records branch Ref, checked out at Path for the pair Slug,
internal/fabriccore/add.go:67: line length: // ActionRecordsWorktreeUndo removes the records worktree at Path of the new pair Slug, and the branch Ref, empty to keep it:
internal/fabriccore/add.go:162: wrapped break: // RecordsLeftoverTip is the origin tip of an archived leftover records branch,
internal/fabriccore/add.go:429: wrapped break: // addPairAt returns the worktree and the anchor that the steps building or undoing the new pair run at,
internal/fabriccore/doc.go:11: line length: // what proves the target is the verb's to destroy and what work it must not lose, force, an undo, or a pair the action acts on whole.
internal/fabriccore/reconcile.go:63: wrapped break: // With Slug alone it re-points the junction set Paths of that pair at the pair's own anchor instead,
internal/fabriccore/removal.go:32: wrapped break: // SeamPairHandOver names the seam call that drops what the hub records of a removed pair, tidies the stores,
internal/fabriccore/removal.go:200: wrapped break: // A failed action ends the removal, except a failed sibling removal that left no sibling worktree behind,
internal/fabriccore/takeover.go:62: wrapped break: // HasRecord reports that the branch holds the run's status record, StatusRel its path in the worktree,
internal/fabriccore/teardownchild.go:297: line length: // A lost lease keeps the branch, as another process's live one; a refusal or other failure of the records delete is its error,
internal/fabricengine/add.go:2: line length: // The core's add flow decides what is read and run; this file reads it and holds the runners of the kinds only an add lists.
internal/fabricengine/add.go:630: wrapped break: // runBranchFetch fetches the branch Ref from origin into its remote-tracking ref in its store's repository,
internal/fabricengine/add.go:680: wrapped break: // runAnchorRecord gives the adopted records branch Ref, checked out at the action's Path for the pair Slug,
internal/fabricengine/add.go:707: wrapped break: // runAnchorMove moves the forked records content of the new pair Slug from the anchor of Fork to the anchor Paths[0],
internal/fabricengine/cloneflow.go:1: line length: // cloneflow.go drives the clone flow: it reads what the flow asks for and holds the runners of the kinds only a clone lists.
internal/fabricengine/cloneflow.go:312: wrapped break: // A hub that appeared during the origin probes is refused as one that stood before them,
internal/fabricengine/cloneflow.go:345: wrapped break: // runRecordsStoreInit makes the one-repository records store at the action's Path from the URL Ref,
internal/fabricengine/destroy.go:1600: wrapped break: // Under Fallback, a removal git declines while the repository still registers the worktree removes the directory itself,
internal/fabricengine/destroy.go:1602: line length: // that is recoverable bookkeeping, not data loss, and a target that reached the gate's checks is one the caller may discard.
internal/fabricengine/destroy.go:1603: wrapped break: // A registration that vanished since the ownership check, by a concurrent prune or an external `git worktree prune`,
internal/fabricengine/destroy.go:1689: wrapped break: // runLeftoverRemove removes the directory at the action's Path that a late writer refilled after its worktree's removal,
internal/fabricengine/destroy.go:1800: wrapped break: // runHubReset removes the hub standing at the action's Path, once it is established as a hub,
internal/fabricengine/destroy.go:1842: wrapped break: // runRecordsWorktreeUndo removes the records worktree of the new pair Slug, built at the pair's layout,
internal/fabricengine/destroy.go:1873: wrapped break: // runTakeoverReplay moves the branch of the records worktree at the action's Path back to SHA, dropping the entry commit,
internal/fabricengine/destroy.go:1884: line length: // runTakeoverEntryDrop moves the branch of the records worktree at the action's Path back to SHA, dropping the entry commit.
internal/fabricengine/destroy.go:1890: wrapped break: // runJunctionRemove removes the stale junction Ref from the code worktree of the pair Slug through the gate,
internal/fabricengine/doc.go:498: wrapped break: // A run keeps the token of each path and branch it creates in `createdTokens`, beside its mutation record,
internal/fabricengine/doc.go:502: line length: // The action's `Owner` and `Dirt` fields pick the ownership kind and the dirtiness declaration through a mapping the gate owns,
internal/fabricengine/executor.go:73: wrapped break: // an action list runs in order through runners until its first action that is not done,
internal/fabricengine/reconcile.go:258: wrapped break: // runDormantWeftCreate creates the records branch Ref and its worktree for the raw code worktree at the action's Path,
internal/fabricengine/runners.go:292: wrapped break: // runAnchorMarkerCommit commits the anchor marker of the anchor Paths[0] in the records worktree at the action's Path,
internal/fabricengine/runners.go:299: wrapped break: // runOwnerArchive archives the local tip of the checkout at the action's Path, the side Message of the pair Ref,
internal/fabricengine/runners.go:321: wrapped break: // The prune itself is bookkeeping: a failed one leaves a stale registration a later prune or reconcile reports,
internal/fabricengine/runners.go:347: wrapped break: // With Slug alone it re-points the junction set Paths of that pair at the pair's own anchor instead,
internal/fabricengine/runners.go:398: wrapped break: // The commit's Warp-SHA trailer names the pair's code tip: the task worktree's HEAD, else the tip of the task branch Ref,
internal/fabricengine/runners.go:458: line length: // runPush pushes the commit of the action's Refspec, "<commit>:refs/heads/<branch>", to that branch on its store's origin.
internal/fabricengine/runners.go:482: wrapped break: // The pair hand-over seam first drops what the hub records of the removed pair and tidies both stores,
internal/fabricengine/runners.go:522: wrapped break: // finishTeardownHold runs or hands over job under the run's held teardown lock, which it releases,
internal/fabricengine/takeoverwrite.go:230: wrapped break: // runTakeoverEntryCommit writes the action's takeover entry into the status record Paths[0] of the records worktree at Path,
internal/fabricengine/takeoverwrite.go:230: line length: // runTakeoverEntryCommit writes the action's takeover entry into the status record Paths[0] of the records worktree at Path,
