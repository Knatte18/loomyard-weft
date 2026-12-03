The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/fabriccore/action.go:19: wrapped break: // ActionRefMove moves origin's branch Ref to SHA from the code worktree of the verb's pair, leased on Expect,
internal/fabriccore/action.go:210: wrapped break: // Ended are the runs origin ended whose commits a records replay keeps under a local tag instead of replaying,
internal/fabriccore/action.go:389: wrapped break: // Commit is the commit an ActionReanchorCommit, an ActionWeftCommit, an ActionCommit of StoreCode
internal/fabriccore/replay.go:408: line length: // setAsideTagAction is the action that keeps the commit sha of the replayed checkout under the local set-aside tag of slug.
internal/fabricengine/anchorchange.go:548: wrapped break: // runAnchorUnwire removes, at the anchor change's old anchor, the pair's junctions, their exclude entries,
internal/fabricengine/anchorchange.go:573: line length: // runMoveRecordWrite writes the integration's upstream tip SHA into the anchor change's move record before the branch moves,
internal/fabricengine/codetipsettle.go:90: line length: // unreadableTips names each local branch and remote-tracking ref in repo whose tip commit does not read, with git's error.
internal/fabricengine/commit.go:198: wrapped break: // runWeftCommit commits Paths in the records worktree of the run's pair under the write lock its verb holds,
internal/fabricengine/commit.go:206: wrapped break: // runCorrespondenceWrite records in the correspondence index of the run's pair
internal/fabricengine/commitweftpaths.go:39: wrapped break: // commitRecordsPaths stages and commits exactly relPaths, scoped under anchorRel, in the weft worktree at weftPath,
internal/fabricengine/destroy.go:974: line length: // The tracked-except kind refuses a dirty path outside its own paths, and the tracked-on kind one on the paths it rewrites;
internal/fabricengine/destroy.go:1604: wrapped break: // unstageTree removes every index entry under the repository-relative slash path root of the checkout at repoDir,
internal/fabricengine/destroy.go:1606: line length: // It lives beside the gate since it drops index content, but its caller holds the weft write lock and checks nothing more.
internal/fabricengine/destroy.go:3128: wrapped break: // runRefMove moves origin's branch Ref to the action's SHA from the code worktree of the verb's pair, leased on Expect,
internal/fabricengine/destroy.go:3154: wrapped break: // runParentReset resets the parent branch checked out at the action's Path to SHA, its upstream,
internal/fabricengine/destroy.go:3170: wrapped break: // runReplayPick resets the checkout at the action's Path onto SHA and cherry-picks Commits through the gate,
internal/fabricengine/destroy.go:3201: wrapped break: // runMergeReset resets the code checkout of the run's pair to the action's SHA, its commit before the merge,
internal/fabricengine/doc.go:759: wrapped break: // a pull, a commit or a merge on the pair whose two sides it moves, an anchor change on the change it holds,
internal/fabricengine/doc.go:771: line length: // The reader opens one repository handle per directory, which its reads, the verb's lock callbacks and the run's runners share.
internal/fabricengine/doc.go:772: line length: // It is the package's one caller of `gitrepo.New`: every other site takes its handle from a reader, or from a caller that has one.
internal/fabricengine/handover.go:148: wrapped break: // runNoticePost posts the notice line Message under the topic Ref through the run's notifier,
internal/fabricengine/handover.go:164: line length: // runHandOverMarkWrite writes this machine's hand-over mark of the run Slug, naming the machine Ref and the entry time Message.
internal/fabricengine/handover.go:421: line length: // lastTransitionCommitOn returns the newest commit in repo on ref's first-parent line whose Run-Transition trailer is slug.
internal/fabricengine/landing.go:132: wrapped break: // landingCommits returns the landing commits of the branch checked out at l that origin's tracking ref lacks,
internal/fabricengine/landing.go:215: wrapped break: // aheadByOnly reports whether the branch at l is ahead of its tracking ref by first-parent commits among tips alone,
internal/fabricengine/merge.go:531: line length: // A failed conclude rolls nothing back: the record stays, a continue finishes the merge, and it fails with *ErrMergeIncomplete.
internal/fabricengine/pathtracked.go:19: wrapped break: // pathTracked reports whether relPath, slash-separated and relative to worktreeDir, is in the index of repo,
internal/fabricengine/pull.go:626: wrapped break: // runReanchorCommit commits, under the records write lock of the run's pair, the empty records commit
internal/fabricengine/pushclassified.go:108: wrapped break: // lastErr is the error of the push or retry run last, and pushes and retries count those run so far,
internal/fabricengine/replay.go:744: wrapped break: // runByEntryApply applies the action's commit SHA by entry onto the checkout at Path,
internal/fabricengine/replay.go:788: wrapped break: // runByEntryCommit commits in the checkout at the action's Path what the replayers kept of the commit SHA,
internal/fabricengine/runners.go:374: wrapped break: // runUpstreamFastForward fast-forwards the checkout at the action's Path to its SHA,
internal/fabricengine/runners.go:420: wrapped break: // runRecordsReplay replays the local commits of the checkout at the action's Path onto its Ref,
internal/fabricengine/runners.go:559: wrapped break: // With neither it commits Paths, scoped to the anchor of the verb's pair, in that pair's records worktree,
internal/fabricengine/worktreeseam.go:122: wrapped break: // fireTookInAt tells the installed seam that the code worktree at worktree, whose handle is repo,
internal/gitrepo/merge.go:398: wrapped break: // commitTreeArgs returns the git arguments that commit tree with parents and message,
internal/gitrepo/remoterefslock.go:45: wrapped break: // The lock is not reentrant: a holder runs no pull or push through this package, since each takes the lock itself,
internal/gitrepo/treereads.go:4: line length: // They also cover the patches, the patch id, the index and file listings, the ignore check and the tree of the working tree.
