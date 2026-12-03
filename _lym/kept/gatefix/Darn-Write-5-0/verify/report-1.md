The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/fabricengine/add.go:153: wrapped break: // A task worktree path that already exists is refused, except a directory that only git-ignored files fill,
internal/fabricengine/add.go:157: wrapped break: // Under opts.Anchor naming another directory, the forked weft's content and marker move there
internal/fabricengine/add.go:325: wrapped break: // An adopted local warp branch is the pair's own, so origin's copy is not consulted, except by AdoptOnly,
internal/fabricengine/add.go:414: wrapped break: // readStores reads the code remotes, the records repository, the records worktree path and a held branch,
internal/fabricengine/add.go:583: wrapped break: // runAnchorRecord gives the adopted records branch Ref, checked out at Path for the pair Slug,
internal/fabricengine/addadoptonly.go:1: wrapped break: // addadoptonly.go holds the adopt-only part of pair creation: its typed refusals,
internal/fabricengine/addadoptonly.go:75: wrapped break: // A directory here is not always a live pair: a leftover a late writer refilled after a remove is no worktree,
internal/fabricengine/ancestors.go:12: wrapped break: // Symlinks are resolved in both paths, since a link at an intermediate segment of target
internal/fabricengine/anchorchange.go:1: wrapped break: // anchorchange.go changes one worktree's anchor, moving the weft or integrating an upstream change,
internal/fabricengine/anchorchange.go:30: wrapped break: // A change with nothing to do, because the worktree already sits at the requested anchor,
internal/fabricengine/anchorchange.go:68: wrapped break: // A change of any kind but none writes the move record with this process's pid and start time,
internal/fabricengine/anchormarker.go:109: wrapped break: // A branch whose committed marker is absent or blank gets an anchor derived from its tip tree,
internal/fabricengine/archive.go:68: wrapped break: // A push refused with a bare "(failed)", "cannot lock ref" or "missing necessary objects" is retried
internal/fabricengine/beamline.go:26: wrapped break: // RecordsOnly reports whether the commit changes, against its first parent, only paths under the pair's lym directory,
internal/fabricengine/beamline.go:31: wrapped break: // BeamLineCommits lists, oldest first, the commits on a worktree pair's first-parent line that its merge base with
internal/fabricengine/boardweft.go:15: wrapped break: // A local boardBranch is adopted; one only origin carries starts a local tracking branch; otherwise the weft remote is
internal/fabricengine/boltreplay.go:26: wrapped break: // CommitRuns returns the slugs of the runs a commit of paths touches,
internal/fabricengine/cleanup.go:43: wrapped break: // Under apply, an orphan is archived and deleted only when its slug's teardown lock is taken on one try
internal/fabricengine/cleanup.go:48: wrapped break: // An orphan whose origin tip the local tip does not contain gets a second archive tag at that tip,
internal/fabricengine/cleanupremotewarp.go:22: wrapped break: // With apply, each candidate goes through the destructive gate, leased to the tip observed at enumeration,
internal/fabricengine/cleanupremotewarp.go:24: wrapped break: // The landed check counts a local tag as holding the tip's commits,
internal/fabricengine/cleanupremotewarp.go:271: wrapped break: // Each tag carries the commands that move it under the code store's archive prefix and delete the plain ref,
internal/fabricengine/clone.go:25: wrapped break: // staleFabricAnchorName is the pre-rename marker filename,
internal/fabricengine/clone.go:206: wrapped break: // observedTip is the tip of recordsBranch under the records namespace on origin at the precondition check,
internal/fabricengine/clone.go:215: wrapped break: // A one-URL clone reads origin's layout first,
internal/fabricengine/clone.go:225: wrapped break: // validatedRecordedAnchor returns the anchor a marker records, once validated, since an absolute or escaping anchor
internal/fabricengine/clone.go:257: wrapped break: // refStorageIsNotFiles reports whether the repository at dir keeps its refs in a storage
internal/fabricengine/clone.go:356: wrapped break: // refuseUncheckedOutWarpClone returns an error when the freshly cloned warp worktree sits on an unborn branch,
internal/fabricengine/clone.go:482: wrapped break: // lymWrittenInPrime lists the paths lym itself writes in the prime code store and git ignores,
internal/fabricengine/clone.go:736: wrapped break: // readJoinedBoardRecords reads the warp binding and the shortname
internal/fabricengine/clone.go:780: wrapped break: // With the seed mark it removes the hub, so no hub is left for a reconcile to push unleased,
internal/fabricengine/coalesce.go:101: wrapped break: // When the lock is held, it returns nil at once with nothing pushed,
internal/fabricengine/codetipsettle.go:1: wrapped break: // codetipsettle.go fetches a pair's tips or a worktree's records, classes a failed fetch as local or origin's,
internal/fabricengine/codetipsettle.go:105: wrapped break: // It fetches the pair's records branch and commits, in the pair's records worktree,
internal/fabricengine/commit.go:89: wrapped break: // The two refusals are different typed errors,
internal/fabricengine/commit.go:184: wrapped break: // runCorrespondenceWrite records in the run's correspondence index
internal/fabricengine/commitweftpaths.go:16: wrapped break: // It takes the weft write lock itself, since independent callers would otherwise race on the git index lock,
internal/fabricengine/commitweftpaths.go:65: wrapped break: // Matching content is a path the worktree's index tracks, even when deleted from disk,
internal/fabricengine/config.go:107: wrapped break: // The pathspec, the warp exclude list and the secret-file key reach every worktree of the hub, so every pair converges
internal/fabricengine/destroy.go:230: wrapped break: // ownedRegisteredLinkedWorktree declares target as owned
internal/fabricengine/destroy.go:241: wrapped break: // ownedPairWarpCheckout declares target as owned when it is a registered linked worktree of the warp repo at repoDir
internal/fabricengine/destroy.go:253: wrapped break: // ownedMovePathspecs declares target as owned when it lies at or under one of pathspecs,
internal/fabricengine/destroy.go:259: wrapped break: // ownedUntrackedTrackedAt declares target as owned when it lies in the worktree at worktree,
internal/fabricengine/destroy.go:345: wrapped break: // ownedPairWeftBranch declares branch as owned when it is exactly RecordsBranchName(warpBranch),
internal/fabricengine/destroy.go:386: wrapped break: // dirtyTrackedOn declares a probe of tracked files that refuses only on a dirty path in paths,
internal/fabricengine/destroy.go:393: wrapped break: // dirtyTrackedExcept declares a probe of tracked files that refuses only on a dirty path outside ownPaths,
internal/fabricengine/destroy.go:450: wrapped break: // dirtyArchivedOnRemote declares that the remote branch's tip is covered by the archive tag archiveTag,
internal/fabricengine/destroy.go:817: wrapped break: // The exposure stays narrow, since git re-checks its own removal and reset, and the RemoveAll fallbacks fire only
internal/fabricengine/destroy.go:948: wrapped break: // "Another ref" excludes every copy of the same branch, local and remote-tracking,
internal/fabricengine/destroy.go:982: wrapped break: // checkUnlandedWork refuses a checked-out local branch,
internal/fabricengine/destroy.go:1211: wrapped break: // A directory left on disk is removed under container when git exited cleanly (a late writer refilled it)
internal/fabricengine/destroy.go:1243: wrapped break: // RemoveStrayTaskPath deletes the stray directory, one no registered linked worktree owns, at slug's task worktree path
internal/fabricengine/destroy.go:1484: wrapped break: // pathOwnershipOf returns the ownership the gate checks action's target against; an action naming no proof gets the
internal/fabricengine/destroy.go:1500: wrapped break: // pathDirtinessOf returns the dirtiness check the gate runs for action; an action naming none gets the zero dirtiness,
internal/fabricengine/destroy.go:1513: wrapped break: // Under Fallback, the directory is removed directly, with the same request, when git declines a worktree the
internal/fabricengine/destroy.go:1555: wrapped break: // The code worktree at Path loses its fabric links first, and the run produces the links swept and whether its path
internal/fabricengine/destroy.go:1622: wrapped break: // branchOwnershipOf returns the ownership the gate checks action's branch against; an action naming no proof gets the
internal/fabricengine/destroy.go:1780: wrapped break: // runTakeoverReplay moves the branch of the records worktree at the action's Path back to SHA, dropping the entry commit,
internal/fabricengine/destroy.go:1798: wrapped break: // runJunctionRemove removes the stale junction Ref from the code worktree of the pair Slug through the gate,
internal/fabricengine/destroy.go:1820: wrapped break: // removeLink runs the gate, then removes the link req.target, rooted at req.container so a symlink planted in its
internal/fabricengine/destroy.go:1854: wrapped break: // It appends KindBranchDeleted to rec via AppendRef, since a branch is a ref and needs no hub-relative conversion,
internal/fabricengine/destroy.go:1941: wrapped break: // The hub must be the directory this clone created, and the ref the prime's records branch or the board branch,
internal/fabricengine/destroy.go:1975: wrapped break: // a ref at the seed's tip is withdrawn, a ref origin may hold keeps the hub, and a board at another tip is another
internal/fabricengine/destroy.go:2005: wrapped break: // The seed replaces the branch origin holds, and a failed seed moves it back to that tip,
internal/fabricengine/destroy.go:2068: wrapped break: // settleUnansweredSeedPush runs the reads and the withdrawal that fabriccore asks for after a seed push that ended
internal/fabricengine/destroy.go:2072: wrapped break: // keep is the error to stop on with the hub kept; otherwise rollBack is the error the seed rolls back with,
internal/fabricengine/destroy.go:2196: wrapped break: // `git worktree add <path>` follows a symlink at its destination, and os.Root cannot reach through the git subprocess,
internal/fabricengine/destroy.go:2201: wrapped break: // Two checks bind containment to the act: stagedWorktreeContained on the leaf after git writes,
internal/fabricengine/destroy.go:2203: wrapped break: // A failed check removes the escaped worktree and the staging debris, so an out-of-container worktree is never
internal/fabricengine/destroy.go:2229: wrapped break: // cleanupStagingDebris removes whatever the staging path resolves to, which git may have registered,
internal/fabricengine/destroy.go:2255: wrapped break: // The leaf may have been swapped for a symlink between the check and the rename, which would rename that link onto
internal/fabricengine/destroy.go:2295: wrapped break: // The name is unpredictable and the mode 0700, so a planter under another UID cannot pre-plant a symlink at it
internal/fabricengine/destroy.go:2354: wrapped break: // ResetParentToOrigin moves the code branch checked out at l back to its tracking ref with `git reset --keep`,
internal/fabricengine/destroy.go:2401: wrapped break: // Before each move it keeps the local tip under a local `archive/<slug>/<tip>` tag, which a later remote teardown of
internal/fabricengine/destroy.go:2406: wrapped break: // Before a records branch moves, each untracked, unignored file the origin tip tracks is removed,
internal/fabricengine/destroy.go:2497: wrapped break: // untrackedOnPaths returns the untracked, unignored files of the checkout at worktree that paths names,
internal/fabricengine/destroy.go:2565: wrapped break: // cherryPickOnto runs the gate against req, resets repo to onto keeping uncommitted changes,
internal/fabricengine/destroy.go:2645: wrapped break: // dropTakeoverEntryAndReplayOnto runs the gate against req, resets repo to base, the tip the takeover entry commit was
internal/fabricengine/destroy.go:2696: wrapped break: // The gate runs against every pathspec, owning what lies under them with dirtiness not applicable,
internal/fabricengine/destroy.go:2778: wrapped break: // runRefMove moves origin's branch Ref to the action's SHA through the gate, leased on Expect, from the pair's code
internal/fabricengine/destroy.go:2803: wrapped break: // runParentReset resets the parent branch checked out at the action's Path to SHA, its upstream,
internal/fabricengine/destroy.go:2819: wrapped break: // runReplayPick resets the checkout at the action's Path onto SHA and cherry-picks Commits through the gate,
internal/fabricengine/destroy.go:2848: wrapped break: // runMergeReset resets the code checkout of the run's pair to the action's SHA, its commit before the merge,
internal/fabricengine/destroy.go:2868: wrapped break: // The gate refuses the prime checkout, a pair on parentBranch, a detached HEAD, and a pair whose weft is on another
internal/fabricengine/destroy.go:2871: wrapped break: // It also moves the pair's task branch on origin to sha, so a later push is not rejected as diverged,
internal/fabricengine/destroy.go:2877: wrapped break: // If the checkout rewrite fails after the remote moved, the error says so,
internal/fabricengine/destroy.go:2953: wrapped break: // describeCommits renders each commit as an indented `<short sha> <subject>` line,
internal/fabricengine/doc.go:2: wrapped break: // It runs the git of every fabric verb over two `internal/gitrepo.Repo` stores,
internal/fabricengine/doc.go:9: wrapped break: // This package reads the facts a rule asks for, runs the actions it lists,
internal/fabricengine/doc.go:35: wrapped break: // The reader opens one repository handle per directory, shared by its reads, the verb's locks and the run's runners,
internal/fabricengine/doc.go:46: wrapped break: // A runner takes its inputs from its action's fields and the run's `runEnv`,
internal/fabricengine/doc.go:54: wrapped break: // a removal of a path, a worktree, a link or a branch, a branch delete or leased force push on a remote,
internal/fabricengine/doc.go:59: wrapped break: // Containment resolves symlinks up to the target's last component,
internal/fabricengine/doc.go:78: wrapped break: // Every mutating verb builds one `*Mutations` recorder, threads it through everything it performs,
internal/fabricengine/doc.go:88: wrapped break: // The required seams are the run-records paths, the run locks and the status codec,
internal/fabricengine/doc.go:91: wrapped break: // The optional seams are the worktree seam, the push notifier, the Bolt replayers,
internal/fabricengine/fabric.go:41: wrapped break: // newPaired returns a Fabric over the checkouts at warpPath and weftPath,
internal/fabricengine/fabric.go:136: wrapped break: // A complete pair has its sibling worktree present, its junctions resolving into it,
internal/fabricengine/failedpush.go:1: wrapped break: // failedpush.go holds the failed-push record, one machine-local file per repository side and branch,
internal/fabricengine/failedpush.go:173: wrapped break: // lymVerbDir returns the anchored directory a lym verb of the code worktree at worktreeRoot must run in,
internal/fabricengine/forkrecords.go:17: wrapped break: // The root's entries stay tracked in the index but are never written to disk,
internal/fabricengine/gitexclude.go:2: wrapped break: // Edits are locked and replaced atomically: a truncating write would let a concurrent reader write back an empty file
internal/fabricengine/gitexclude.go:30: wrapped break: // mutateGitExclude applies rewrite to the `.git/info/exclude` of the repository checked out at repoDir,
internal/fabricengine/gitexclude.go:32: wrapped break: // It returns the exclude file's resolved path wherever it is known, error returns included,
internal/fabricengine/handover.go:21: wrapped break: // owedTipPushedHook is a test seam that runs right after the owed code tip's push,
internal/fabricengine/handover.go:55: wrapped break: // It pushes the owed code tip, archives the local tips origin lacks under owner archive tags,
internal/fabricengine/housekeeping.go:3: wrapped break: // gc deletes only unreachable objects older than a day and expired reflog entries,
internal/fabricengine/housekeeping.go:35: wrapped break: // maintenance.auto=false is needed as well,
internal/fabricengine/housekeeping.go:62: wrapped break: // The gc is skipped when probe reports another pair's live session or fails,
internal/fabricengine/hubworkspace.go:53: wrapped break: // It returns an error and writes nothing when the prime cannot be resolved, the builder's check fails,
internal/fabricengine/hubworkspace.go:282: wrapped break: // The prime's folder is named after its branch (its directory name when HEAD is detached), and names holds the hub file's
internal/fabricengine/hubworkspace.go:286: wrapped break: // a pair that fails to resolve, or whose worktree is not a direct child of the hub, is skipped,
internal/fabricengine/hubworkspace.go:377: wrapped break: // A filepath.Rel error is returned rather than collapsed to an empty path,
internal/fabricengine/index.go:25: wrapped break: // It is returned even after the index is rebuilt once from the trailer history,
internal/fabricengine/index.go:149: wrapped break: // The index file survives a checkout, and entries recorded on the previous branch still pass the existence check,
internal/fabricengine/integrateweft.go:33: wrapped break: // A conflicting local commit stops the integration with ErrIntegrateConflict, and a tracked change on a path the result
internal/fabricengine/integrateweft.go:79: wrapped break: // integrateBuild builds commits in a temporary index file,
internal/fabricengine/integrateweft.go:189: wrapped break: // reroot moves every tracked file under a wired name from under the anchor from to under the anchor to,
internal/fabricengine/junction.go:104: wrapped break: // The exclude entry must exist before anything writes into .lym,
internal/fabricengine/junction.go:342: wrapped break: // An unexpected junction state (a real directory, or a link to an unexpected target) aborts the operation
internal/fabricengine/junctionnames.go:80: wrapped break: // The set is wider than the pathspec set by the structural never-committed directories,
internal/fabricengine/latewriter_windows.go:13: wrapped break: // isLateWriterError reports whether err is a directory that gained an entry while being deleted,
internal/fabricengine/leftovers.go:26: wrapped break: // It removes only an untracked file that the per-directory ignore files of the commit base ignore,
internal/fabricengine/merge.go:55: wrapped break: // Conflicts are a result state, not an error: the call returns them with a nil error and leaves the pair mid-merge,
internal/fabricengine/merge.go:77: wrapped break: // The fetch runs before the weft write lock is taken; the check and fast-forward run inside it,
internal/fabricengine/mergeguards.go:131: wrapped break: // A merge concluded on a detached HEAD lands a commit no ref reaches, so refusing before the attempt starts is the only
internal/fabricengine/mergelifecycle.go:79: wrapped break: // The lookup is best-effort: a failed geometry read is logged and yields no paths,
internal/fabricengine/mergestage.go:40: wrapped break: // MergeUntrackedFiles returns the untracked, non-ignored, worktree-relative paths in the task worktree's warp checkout,
internal/fabricengine/mergestate.go:17: wrapped break: // mergeStateFileName is the merge-state record's fixed filename inside the weft worktree's gitdir,
internal/fabricengine/mergestate.go:46: wrapped break: // Reads and writes go through internal/state's locked, atomic-replace helpers rather than a raw os.WriteFile,
internal/fabricengine/mergestate.go:47: wrapped break: // since sibling verbs' guards read this record from other processes without a shared lock
internal/fabricengine/mergestate.go:114: wrapped break: // Records are globbed in the prime pair's .git and in every linked pair's .git/worktrees/<name>/,
internal/fabricengine/moverecord.go:52: wrapped break: // With one it returns the way forward,
internal/fabricengine/mutation.go:31: wrapped break: // It falls back to the absolute slashed path when filepath.Rel errors,
internal/fabricengine/mutation.go:73: wrapped break: // Extend appends every entry of other to m verbatim, with no path conversion and no logging,
internal/fabricengine/originreconcile.go:28: wrapped break: // RetryBound and RetryInterval bound the ls-remote retries after a transport failure,
internal/fabricengine/originreconcile.go:102: wrapped break: // It returns the effective owner of slug, the subject `lym adopt` takes to move it,
internal/fabricengine/originreconcile.go:262: wrapped break: // originTargets returns the judged targets that have an origin tracking ref, the slug of every pair the scope covers,
internal/fabricengine/originreconcile.go:335: wrapped break: // It tears down the local pair of each run origin has ended before any branch moves; a judge-only scope runs none
internal/fabricengine/originreconcile.go:339: wrapped break: // A transport failure that outlasts the retry bound sets the report's Unreachable with a nil error,
internal/fabricengine/originreconcile.go:411: wrapped break: // They are held through the retries of an unreachable origin, so every fetch and every push's tracking-ref write of both
internal/fabricengine/originreconcile.go:446: wrapped break: // readOriginOwners asks seams.OwnerOf, once per slug, whether another machine owns the entry,
internal/fabricengine/originreconcile.go:448: wrapped break: // It returns the owner and the adopt subject of each slug read as owned elsewhere,
internal/fabricengine/originreconcileended.go:2: wrapped break: // It runs the teardown rule over the ended runs this machine records, through the injected seam,
internal/fabricengine/originreconcilemoves.go:106: wrapped break: // While the write lock is free and the push lock is held,
internal/fabricengine/ownerarchive.go:157: wrapped break: // It returns those of the slugs keep admits whose commit the slug's branch on that side's origin does not contain,
internal/fabricengine/ownerarchive.go:213: wrapped break: // readSideOwnerArchives returns the owner archive tags on the origin of the repository at dir
internal/fabricengine/ownerarchive.go:214: wrapped break: // that keep admits and whose commit the branch branchOf names for the slug does not contain,
internal/fabricengine/pairbranch.go:179: wrapped break: // readPairOtherPrefix reads the code origin's branches ending in "/" and slug into facts,
internal/fabricengine/parenttips.go:395: wrapped break: // A records store whose origin layout cannot be read is not pulled, since with no fetch refspec for origin's namespace
internal/fabricengine/pendingflags.go:111: wrapped break: // It marks the owed sides pending, acquires the lock,
internal/fabricengine/pendingteardown.go:2: wrapped break: // The command writes the record before it hands the job to its detached child,
internal/fabricengine/prune.go:112: wrapped break: // The probe checks tracked files only, since `git worktree remove --force` discards those silently,
internal/fabricengine/pull.go:55: wrapped break: // ErrNoSurvivingAnchor is returned by Fabric.Pull when the new upstream tip reaches no recorded correspondence entry,
internal/fabricengine/pull.go:60: wrapped break: // ErrWarpDirty is returned by Fabric.Pull when warp would have to move
internal/fabricengine/pull.go:167: wrapped break: // It brings the weft level with origin first, then fetches and inspects warp,
internal/fabricengine/pull.go:175: wrapped break: // A warp-side failure reports the accumulated result rather than unwinding the weft pull,
internal/fabricengine/pull.go:189: wrapped break: // runPull runs the pull flow and returns the snapshot it ended on beside the result,
internal/fabricengine/pull.go:564: wrapped break: // runReanchorCommit commits, under the records write lock,
internal/fabricengine/pull.go:602: wrapped break: // hubLocation resolves the location of the warp worktree paired with f's weft, from the weft sibling's own name,
internal/fabricengine/pull.go:661: wrapped break: // weftEndedByOrigin reports which runs the local weft commits ahead touch that origin has ended,
internal/fabricengine/pull.go:751: wrapped break: // withTransportCause returns fetchErr joined with the transport failure that asking origin for the warp branch meets,
internal/fabricengine/pull.go:765: wrapped break: // primeAheadByOwedTips reports whether l is the hub's prime and every commit its code branch holds past the tracking ref
internal/fabricengine/pull.go:767: wrapped break: // A branch with no such commit, or a diverged one, reports false,
internal/fabricengine/pushanchored.go:30: wrapped break: // ErrEntryEnded is wrapped by the error of a records push skipped because its branch is gone from origin and its entry
internal/fabricengine/pushanchored.go:174: wrapped break: // A side still unpushed once the backoff is spent, or a branch lookup that cannot reach origin,
internal/fabricengine/pushanchored.go:179: wrapped break: // another machine's takeover entry that push.Here does not hold pushes neither side
internal/fabricengine/pushanchored.go:185: wrapped break: // While any holder has that lock exclusive it pushes nothing,
internal/fabricengine/pushanchored.go:193: wrapped break: // A code side rejected by an origin tip that no transition of the run names resets that tip,
internal/fabricengine/pushanchored.go:197: wrapped break: // A process that has not supplied the run-records paths, or the status codec when push.Here is not zero,
internal/fabricengine/pushanchored.go:384: wrapped break: // A positive wait that ran out records a failed push of class PushFailureTeardownLock against the records branch,
internal/fabricengine/pushclassified.go:116: wrapped break: // A takeover (a *TakeoverError or an error wrapping ErrHandedOver) or a *fabriccore.Refusal it reports is returned as is,
internal/fabricengine/pushclassified.go:352: wrapped break: // It fetches and pushes again only while origin's tip is contained in the local tip,
internal/fabricengine/pushclassified.go:384: wrapped break: // resetUnnamedTip resets origin's code branch to the code tip the run's last transition on origin names,
internal/fabricengine/pushclassified.go:386: wrapped break: // It reports false and changes nothing when the run has no transition on origin, this repository lacks the named tip,
internal/fabricengine/pushclassified.go:852: wrapped break: // A run taken over by a machine other than here returns a *TakeoverError, or an error wrapping ErrHandedOver,
internal/fabricengine/pushlockholder.go:30: wrapped break: // A record that cannot be written or removed is logged at Warn and the lock is still held and released,
internal/fabricengine/reconcile.go:202: wrapped break: // readMarker reads the pair's layout from its own anchor marker, the refusal of a blank marker,
internal/fabricengine/reconcile.go:243: wrapped break: // runDormantWeftCreate creates the records branch Ref and its worktree for the raw code worktree at the action's Path,
internal/fabricengine/reconcile.go:291: wrapped break: // Existence is decided by git's worktree registration, not by the directory alone,
internal/fabricengine/reconcile.go:303: wrapped break: // An unborn branch reports its name, since it is the ordinary state right after a clone of an empty remote
internal/fabricengine/reconcile.go:346: wrapped break: // the anchored directory is warp-repo content that may hold a hand-authored symlink,
internal/fabricengine/reconcile.go:384: wrapped break: // linkIsFabricOwned reports whether the link at linkPath resolves inside the slug's paired weft worktree,
internal/fabricengine/recordsgit.go:107: wrapped break: // An ignored file matching the entry must not count as a match,
internal/fabricengine/recordsgit.go:131: wrapped break: // The block holds `Warp-SHA: <the warp checkout's HEAD>`, left out while the warp has no commit,
internal/fabricengine/recordsgit.go:209: wrapped break: // recordPushIfAdvanced records KindBranchPushed for repo's current branch,
internal/fabricengine/recordslayout.go:34: wrapped break: // originNamespaceAt returns the remote ref namespace of the repository whose worktree is at dir,
internal/fabricengine/recordslayout.go:40: wrapped break: // A store marked as a records store by the prime's records branch key, a push refspec into the namespace,
internal/fabricengine/recordslayout.go:41: wrapped break: // or a branch merge setting under it, but lacking a namespaced fetch refspec or an origin,
internal/fabricengine/recordslayout.go:42: wrapped break: // is an error matching ErrRecordsLayout,
internal/fabricengine/recordsprobe.go:1: wrapped break: // recordsprobe.go implements the pre-hub weft probe: a shallow, throwaway clone of the weft candidate,
internal/fabricengine/recordsprobe.go:46: wrapped break: // It reads the warp-binding and anchor evidence in the clone's HEAD commit, only as the judgment asks for it,
internal/fabricengine/reflog.go:1: wrapped break: // reflog.go reads a remote-tracking ref's reflog
internal/fabricengine/refscanner.go:43: wrapped break: // A bare word ending in the weft suffix counts only outside quotes and outside a `lym gate` invocation,
internal/fabricengine/refscanner.go:70: wrapped break: // A separator-prefixed name is found with quotes intact; a bare word is searched on a copy with quoted spans and
internal/fabricengine/refscanner.go:203: wrapped break: // the readers cat, head, tail, ls, wc, grep, jq and cut, `lym` help, the `lym fabric` readers,
internal/fabricengine/refscanner.go:208: wrapped break: // Quoted spans are text; a substitution is found with only single-quoted spans blanked, because a shell runs
internal/fabricengine/refscanner.go:252: wrapped break: // dropStderrRedirections blanks each whitespace-delimited unquoted token equal to one of stderrRedirections,
internal/fabricengine/refscanner.go:318: wrapped break: // A `$` followed by whitespace, a double quote or the segment's end passes, so a regex anchor such as `a$` is read-only
internal/fabricengine/refscanner.go:347: wrapped break: // It reports false when any word holds `$` or a backslash, quoted or not, or an unquoted brace or parenthesis,
internal/fabricengine/refscanner.go:542: wrapped break: // An unquoted glob character is rejected in a word the form does not judge,
internal/fabricengine/remoteleftover.go:23: wrapped break: // leftoverDivergedWarp is a remote warp branch that is neither the new branch's base nor an ancestor of it,
internal/fabricengine/remoteonly.go:12: wrapped break: // RemoteOnlyCommits fetches the warp origin and returns the tip of the remote branch named like the warp checkout's
internal/fabricengine/remoteteardown.go:525: wrapped break: // Holding the lock, it reads the job from jobIn until the parent closes it,
internal/fabricengine/remove.go:46: wrapped break: // Before its first teardown mutation, Remove tags the pair's local weft tip as archive/<slug>/<tip>,
internal/fabricengine/remove.go:52: wrapped break: // The local warp branch is deleted through the destructive gate, whose refusal fills CodeBranchKeptReason
internal/fabricengine/remove.go:58: wrapped break: // A pair whose task worktree is already gone is finished rather than refused, with the steps reported in Steps
internal/fabricengine/remove.go:60: wrapped break: // A path at the task worktree's location that is not a registered linked worktree is reported in StrayPath,
internal/fabricengine/remove.go:65: wrapped break: // The teardown child takes the pair's teardown lock exclusive after the refusals and before the first mutation,
internal/fabricengine/remove.go:81: wrapped break: // It commits the sibling's pending records, then puts a local set-aside/<slug>/<sha> tag on the weft tip,
internal/fabricengine/remove.go:594: wrapped break: // the task worktree's HEAD while that worktree is a present directory,
internal/fabricengine/remove.go:674: wrapped break: // The fallback is narrow because `git worktree remove` also refuses a main working tree, a path that is no worktree
internal/fabricengine/remove.go:675: wrapped break: // of this repo, and a worktree carrying state it will not discard, and deleting after those would turn a typo
internal/fabricengine/remove.go:677: wrapped break: // The fallback is itself gated, because it fires on any nonzero git exit,
internal/fabricengine/remove.go:679: wrapped break: // A directory still on disk after git deleted the registration, or after git's clean exit,
internal/fabricengine/resetsubpathcheck.go:64: wrapped break: // The prime's weft branch supplies it when the remote carries that branch; otherwise the weft's default HEAD does,
internal/fabricengine/runners.go:453: wrapped break: // A failed prune leaves a stale registration a later prune or reconcile reports,
internal/fabricengine/runners.go:630: wrapped break: // The pair hand-over seam drops what the hub records of the removed pair and tidies both stores under that lock,
internal/fabricengine/scratchlink.go:26: wrapped break: // scratchBeforeLinkHook, when non-nil, runs between the classification of the anchor's `.scratch`
internal/fabricengine/scratchlink.go:69: wrapped break: // withoutScratchLink returns names without the scratch link's name,
internal/fabricengine/scratchlink.go:82: wrapped break: // The pattern carries no trailing slash, because git matches a link as a file
internal/fabricengine/scratchlink.go:101: wrapped break: // It keeps the line while another worktree has an entry at that anchored `.scratch` path,
internal/fabricengine/shortnamebinding.go:18: wrapped break: // A read error, a blank value or one that fails the shortname grammar reports not found,
internal/fabricengine/slug.go:2: wrapped break: // Adding a pair must refuse a slug that would create a booby-trapped pair,
internal/fabricengine/slug.go:33: wrapped break: // A slug is by contract a single path component, since every consumer re-derives it with filepath.Base
internal/fabricengine/snapshotorigin.go:1: wrapped break: // snapshotorigin.go holds the snapshot reader's reads of a run's state from origin's branches as last fetched,
internal/fabricengine/snapshotorigin.go:123: wrapped break: // The transition comes from origin's fetched records branch,
internal/fabricengine/snapshotorigin.go:156: wrapped break: // Its machine comes from a status record located by the config's wired names and the prime's anchor,
internal/fabricengine/snapshotpushowed.go:174: wrapped break: // Records are keyed by repo side and branch, so a refused push of the prime's records branch stands for every run
internal/fabricengine/snapshotread.go:140: wrapped break: // dirty reports whether the worktree at dir holds uncommitted changes within scope and pathspec,
internal/fabricengine/status.go:120: wrapped break: // anchorRel scopes the pathspec,
internal/fabricengine/takeover.go:78: wrapped break: // ReadUpstreamTakeover reads the takeover entry of the run slug at the fetched upstream tip of the records worktree at
internal/fabricengine/takeover.go:145: wrapped break: // primeTakeovers reads the takeover entry of each run in ahead
internal/fabricengine/takeover.go:184: wrapped break: // unpushedTransitionSlugs returns the slug each Run-Transition trailer names, over the commits at weftPath that its
internal/fabricengine/takeoverwrite.go:58: wrapped break: // A lock still held when its wait runs out refuses with an error wrapping ErrPairPushRunning,
internal/fabricengine/takeoverwrite.go:181: wrapped break: // runTakeoverLand lands the action's takeover entry of the run Ref on the records worktree at Path of the pair Slug,
internal/fabricengine/taskbranchdiscard.go:18: wrapped break: // The task branch is the one the pair stands on; with no local branch of the pair's names,
internal/fabricengine/taskbranchdiscard.go:20: wrapped break: // It tags the local tip archive/<slug>/<first 12 hex>, deletes the local branch under that tag,
internal/fabricengine/taskbranchdiscard.go:27: wrapped break: // Before its first tip read it takes the slug's teardown lock exclusive, held until the remote half ends,
internal/fabricengine/taskbranchdiscard.go:28: wrapped break: // waiting at most the topology's teardown wait; when that runs out it returns an error wrapping ErrPairPushRunning,
internal/fabricengine/taskpatch.go:19: wrapped break: // The change is the full diff of tracked files, uncommitted changes included,
internal/fabricengine/teardownlock.go:28: wrapped break: // removeAfterTeardownHook, nil in production, runs inside Remove after the worktree teardown,
internal/fabricengine/teardownlock.go:36: wrapped break: // ErrPairBusy is the sentinel a local removal's error wraps
internal/fabricengine/teardownlock.go:92: wrapped break: // It exits with a warning and a nil error, leaving the commits local for the next push,
internal/fabricengine/teardownlock.go:95: wrapped break: // A child whose pair's parent lock was not held at spawn (req.ParentLocked)
internal/fabricengine/topology.go:32: wrapped break: // teardownChildEnds makes an in-process teardown record its remote job as pending and drop it unrun,
internal/fabricengine/warpclean.go:18: wrapped break: // weftExempt names anchor-relative weft paths, or git pathspec globs,
internal/fabricengine/warpexclude.go:36: wrapped break: // SeedWarpExclude loads fabric's config and seeds its warp exclude list under l's anchor into the exclude file of the
internal/fabricengine/weftbranch.go:15: wrapped break: // Otherwise, with consultOrigin set and an origin remote, the branch is fetched into a local tracking branch,
internal/fabricengine/weftwiring.go:82: wrapped break: // Git follows a symlink standing at weftPath itself, so a target swapped in after the caller's check
internal/fabricengine/weftwiring.go:101: wrapped break: // container is the containment boundary every junction must resolve strictly below,
internal/fabricengine/worktreeseam.go:38: wrapped break: // The seeding runs first, under the exclude file's lock, so a caller writes the files the list names only after their
