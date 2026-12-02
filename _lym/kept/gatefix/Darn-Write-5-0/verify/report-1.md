The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/fabricengine/anchorchange.go:508: wrapped break: // Every read and reread under the lock also looks for the `.lym` directories again,
internal/fabricengine/doc.go:750: wrapped break: // A field whose read fetches fetches its side at most once a phase, and again only when an answer's reread names it,
internal/fabricengine/handover.go:476: wrapped break: // lastTransitionCommitOn returns the newest commit on ref's first-parent line in repo
internal/fabricengine/mergeguards.go:165: wrapped break: // sideNotSyncedToUpstream reports whether the HEAD of the checkout at dir has diverged from its upstream,
internal/fabricengine/pushclassified.go:259: wrapped break: // The side field is a cursor: the rule asks it once for the branch and repository and once for the unpushed commits,
internal/fabricengine/pushclassified.go:870: wrapped break: // branchGoneOnOrigin reports whether origin no longer has the current branch of the repository at path,
internal/fabricengine/snapshotread.go:151: wrapped break: // dirty reports whether the worktree at dir holds uncommitted changes within scope and pathspec,
internal/fabricengine/snapshotrecords.go:251: wrapped break: // RecordsBranchHasUpstream reports whether the records repository configures
