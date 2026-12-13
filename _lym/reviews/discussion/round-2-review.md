---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:260
    summary: "D10's two new gated kinds act on targets the tent writes and admit any caller, so their stated bounds are false. fabric-merge's abort resets the own branch to the pre-merge SHA, and its conclude takes its second parent, both from fabric-merge.json in the records worktree's admin dir, which D8 and D11 keep [read, write]. webster-reset moves the origin and local task branch to the batch report's head_sha, which a tented fork writes, checked only against the batch start in a state.json the tent also writes. And no rule limits fabric-merge to a merge task's writer."
    fix: "In D10 (decision-record.md:249-266): (1) Say the broker admits a fabric-merge request only when the caller's identity record names a merge task's writer, darnengine.IsMergeTaskWriter on the record's strand name, as internal/fabriccli/roleguard.go:373 admits it in-process today. State that bound. (2) Replace the claim that the conclusion takes its second parent from the parent tip the host's merge-in recorded with host checks. Before acting, the host checks every SHA it reads from fabric-merge.json (internal/fabricengine/mergestate.go:18, in the weft gitdir per internal/fabricengine/index.go:32) against facts it reads itself. Abort's restore SHA must equal the own branch's tip, or pass D6's ref-moving reset rule: it contains the floor and is an ancestor of the tip or in the trusted reflog. Conclude's second parent must be the tip of the parent branch merge-in merges, read on the host, or an ancestor of it. Anything else refuses, naming the rule. Unverified: whether a staged or fast-forwarded merge-in moves the own branch before conclude, which decides whether abort's target can legitimately differ from the tip. Read internal/fabriccore/mergeflow.go's merge-in outcomes to settle it. (3) For webster-reset, drop 'a target read from lym's own records and never from the caller'. State that the target comes from files the tent writes (the batch report's head_sha, read by reportHeadSHA in internal/websterengine/reset.go:374-377, and state.json under the worktree's _lym/webster). Have the host also refuse a target that is neither an ancestor of the own branch's tip nor in its trusted reflog. State the residual as the bound: the session can steer the reset to any such commit of its own branch, below the pushed tip and on origin too. Unverified: that every legitimate report head passes the ancestor-or-reflog check. (4) Add rows to the tier-2 merge criterion (decision-record.md:323): an abort after the tent rewrote warp_start to an older commit refuses with the branch unchanged, and a fabric-merge request from a non-merge-task session refuses."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    carries: F2
    location: _lym/discussion/decision-record.md:247
    summary: "D10's list of in-tent code-store writers is still not backed by a search of the write entry points. It rests on a package-import search, and the support log leaves the audit to the plan. Three in-tent flows it misses would break after D8: Master's webster record-batch, recover-batch, recheck and accept-audit reach git merge-tree --write-tree, which writes objects; a darn writer's bench-pair lym fabric add, remove and detached push, which the role guard admits; and a hardener round's verbs in its sandbox hubs, which a refusal at the tent mark cannot tell from the code store. The webster-reset handoff is also unplaced: reset's RunE takes the state-mutation lease before planning, so an in-tent wait for the host run holds the lease that run needs."
    fix: "In D10 (decision-record.md:247-271) and the support log's Turn 4 (support-log.md:24-27): (1) Replace the package-import search with a search of gitrepo's write entry points into the code store: methods that write objects, refs or logs, such as MergeTree (internal/gitrepo/merge.go:346, merge-tree --write-tree), the commit, reset, worktree add and remove, and push methods. Trace each to the verbs a tented session runs. Record the search and its result in the support log, and drop 'The plan audits each listed package's in-tent paths' and 'The other packages are not yet audited'. (2) Decide each flow the search finds, at least these three. (a) Master's lym webster record-batch, recover-batch, recheck and accept-audit, through reconcileReportHead or reconcileHead to mergeRejection to gitrepo.MergeTree (internal/websterengine/gitwrap.go:202). Callers: recordbatch.go:563, recoverbatch.go:1019, recheckbatch.go:59 and auditledger.go:207,219. Observed on git 2.53.0: count-objects went from 8 to 9 after git merge-tree --write-tree. Route this check to the host or compute it without writing the code store. Name the choice, and mark unverified whether gitrepo can run merge-tree against a private object directory. (b) The bench-pair add, remove and detached push a research or driver run's darn writer runs (internal/fabriccli/roleguard.go:343-345,373): route them or refuse them with a way forward. (c) The hardener's verbs in sandbox hubs under .lym/harden-sandbox (roleguard.go:376-378): key the refusal on the verb's target repository being the session's code store, not on the tent mark alone. (3) In D10's webster-reset bullet, state that the in-tent branch asks the broker before it takes websterengine.AcquireStateMutation (internal/webstercli/reset.go RunE) or any other webster lock, and reads and writes no webster state itself. internal/runplan/state.go says no unbounded or poll-length wait runs under the lease."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F4
    location: _lym/discussion/decision-record.md:177
    summary: "The embedded-repository refusal still rests on gitexec's doc sentence that a nested repository's filter runs, with no observed result or pin, and the two probes disagree. This round, on git 2.53.0, the embedded repository's clean filter did not run under outer add -A (which added the repository as a 160000 gitlink), add -- nest, or add -u over the tracked gitlink; round 1 reported it running on add -u, commit -a and status. D7's bound also says nothing of a program the host add runs inside the stage confinement, which grants [read, write] on the code store's objects."
    fix: "In D6's rationale (decision-record.md:177) and D7's bound (decision-record.md:218-222), state the observed git 2.53.0 behaviour for each stage form the host runs: add with paths, add -A, add -u, and the update-mode stage of commit -a. Cover both an untracked embedded repository and a tracked gitlink, with the conflicting probe results named, and pin them with a row in the host-execution criterion (decision-record.md:319). In the row, a clean filter defined in an embedded repository's own config writes a marker file; the stage refuses and the marker is absent. In D7's bound, state that any program a host add runs inherits the stage confinement's write on the code store's objects, or narrow that confinement, and say which."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F8
    location: _lym/discussion/decision-record.md:200
    summary: "The remote-refs lock does not order the floor re-read against the background pusher. gitrepo's push transfers outside that lock and takes it only afterwards to write the tracking ref. So the pusher can land commit C on origin while the tracking ref, the floor, is still old; the host takes the free lock, re-reads the stale floor and rewinds below C. D7's rationale, 'the lock orders the two', is false, and the criterion tests only the tracking-ref window."
    fix: "In D7 (decision-record.md:200-202) take a lock that the push holds across its transfer. The candidate is the push round lock: internal/gitrepo/doc.go says a push queues its refspec and the round lock's holder sends it. Unverified: whether gitrepo exposes that lock to a caller other than a push. Otherwise read origin's tip for the branch under the remote-refs lock and use the newer of it and the tracking ref as the floor. Correct the rationale sentence at decision-record.md:215. Add to the host-execution criterion (decision-record.md:319) the interleaving where a push has sent the branch to origin but not yet written the tracking ref."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F10
    location: _lym/discussion/decision-record.md:206
    summary: "The symlink-swap bound now rests on a tenter confinement that no decision defines. A tenter start runs only from an approved policy directory (internal/tenting/tenting.go ErrRefused, ApproveLine), but D7 names no policy file, placeholders, approval or start check for the host git children's grant sets, and D8, D9 and Open risks cover only the agent policy. The grant on the private index copy as a file also fails every stage: git writes an alternate index through a lock file beside it, and the walkthrough lens's probe got Permission denied creating that lock."
    fix: "In D7 (decision-record.md:194-198,206-208): name the tenter policy that confines host git children, where it ships, its placeholders (worktree, git_dir, git_common_dir and the stage's private directory) and its approval by the operator with lym tenter approve. State the check that refuses a brokered operation, naming that approval, while the policy is unapproved. Add to Open risks any tenter test-data parity it needs; unverified whether tenter's test data must hold a second lym policy. Replace the grant on the private index copy with a private directory per stage under lym's state directory, granted [read, write], which holds the copy and its lock."
  - id: F6
    severity: LOW
    class: design
    origin: lens:walkthrough
    carries: F12
    location: _lym/discussion/decision-record.md:75
    summary: "D4 refuses a forwarded subcommand whose toplevel is not the session's worktree, but no named input gives the shim that worktree root: LYM_CODE_STORE is the common dir only. Under a hook's GIT_DIR and GIT_INDEX_FILE, git takes the cwd as the toplevel; the walkthrough lens's probe from wt/sub got wt/sub with an empty prefix, and git add f staged sub/f under the path f."
    fix: "In D3 (decision-record.md:75), name the input that hands the shim the session's worktree root, for example a new LYM_* variable that tentaccount.go's confinement environment sets beside LYM_CODE_STORE. In D4 (decision-record.md:93-94,106), state how a hook's git add run from a subdirectory under GIT_DIR and GIT_INDEX_FILE is checked against that root and turned into root-relative pathspecs, or that it is refused."
  - id: F7
    severity: LOW
    class: design
    origin: lens:walkthrough
    carries: F13
    location: _lym/discussion/decision-record.md:158
    summary: "The host's reset steps ignore the mode and the detached HEAD. D7 updates the index from the target tree for every ref-moving reset, so a forwarded --soft acts as --mixed and git reset --soft HEAD~1 followed by git commit commits the target tree. And under D6's definition, git reset --hard <own tip> on a HEAD detached at Y moves no ref, so the host rewrites the index and worktree but leaves HEAD at Y, where git moves the detached HEAD."
    fix: "In D7 (decision-record.md:191-193), state the host step per mode: --soft moves the ref only, --mixed also resets the index, and --hard also resets the index and the worktree. In D6 (decision-record.md:158-160), state that a reset that moves no ref also writes a detached HEAD to the target, or state the divergence from git as a bound. Add a Decide or host-execution row for --soft."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: open
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: "The fixed-differently ordering, a brokered update-mode stage, then the hooks, then the commit, is accepted."
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: resolved
  - id: F10
    status: open
  - id: F11
    status: resolved
    answer: "Accepted. In the measuring shell, command -v git naming the shim's script shows how PATH resolves for every call that shell makes, and the brokered figure keeps the daemon's log-line count."
  - id: F12
    status: open
  - id: F13
    status: open
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
---

### [BLOCKING] D10's gated kinds trust tent-written targets and admit any caller

**Location:** `_lym/discussion/decision-record.md:260`

**Issue:** The `fabric-merge` merge state, `fabric-merge.json`, lives in the weft worktree's gitdir (`internal/fabricengine/mergestate.go:18`, `index.go:32`). That is `records_git_dir`, which `grants.yaml` grants `[read, write]` and D8 leaves alone. Abort's forced reset (`resetMergeSides`) restores the warp side to the SHA that record names. A tented session that rewrites it therefore gets the host to rewind its own branch to any commit, past D6's floor.

`webster-reset`'s target is the `head_sha` of a batch report a tented fork wrote. It is checked only against a batch start in `state.json` under the worktree's `_lym/webster` (`websterengine.Dir`), which the tent also writes. So "never from the caller" is false for the one host run allowed below the pushed tip.

The record also gives no requester bound for `fabric-merge`. Today only `darnengine.IsMergeTaskWriter` admits the merge verbs, in-process. Three lenses and the handler found this independently.

### [BLOCKING] D10's writer list rests on an import search and misses three in-tent flows (carries F2)

**Location:** `_lym/discussion/decision-record.md:247`

**Issue:** Round 1 asked for the search over write entry points. The record searched package imports instead, and the support log says the other packages "are not yet audited", which leaves a research question to the plan.

The missed flows are concrete:

- Master's `record-batch`, `recover-batch`, `recheck` and `accept-audit` reach `git merge-tree --write-tree`. On git 2.53.0, `count-objects` went from 8 to 9 after that command.
- A research or driver run's darn writer adds, removes and pushes bench pairs, which `roleguard.go:343-345,373` admits.
- A hardener round's sandbox-hub verbs pass the guard, yet a blanket refusal at the tent mark would stop them.

The `webster-reset` route also deadlocks if the in-tent verb waits for the host run while holding the state-mutation lease, which `webstercli/reset.go` takes before planning.

### [MEDIUM] The nested-repository filter claim is still unpinned (carries F4)

**Location:** `_lym/discussion/decision-record.md:177`

**Issue:** The handler's probe on git 2.53.0 never saw the embedded repository's filter run:

- an untracked embedded repository with a commit was staged by `add -A` as a 160000 gitlink;
- `add -- nest` did not run its filter;
- `add -u` over the tracked gitlink did not run it either.

Round 1's lens reported the opposite for `add -u`. The record states neither result and pins none. D7's bound also leaves unstated that a program the host add runs inherits the stage confinement's write on the code store's objects.

### [MEDIUM] The remote-refs lock does not cover the push transfer (carries F8)

**Location:** `_lym/discussion/decision-record.md:200`

**Issue:** `internal/gitrepo/doc.go` says push methods "transfer outside the lock and take it only to write the tracking ref or upstream afterwards". The floor D7 re-reads under that lock can therefore lag a push that already reached origin. The reset then rewinds below a pushed commit, which is the case F8 asked to close.

### [MEDIUM] The host confinement has no policy, and its index-copy grant fails every stage (carries F10)

**Location:** `_lym/discussion/decision-record.md:206`

**Issue:** `tenting.Confinement` runs from a policy directory that tenter refuses until it is approved. D7's per-operation grant sets match no shipped policy, and no decision covers shipping, approving or checking one. The grant on the private index copy as a file also breaks every host stage, since git creates `<copy>.lock` beside the copy. The walkthrough lens's probe got `Permission denied` creating it.

### [LOW] The shim has no named source for the session's worktree root (carries F12)

**Location:** `_lym/discussion/decision-record.md:75`

**Issue:** D4's toplevel check compares against "the session's worktree", but D3 hands the shim only the common dir. Under a hook's location variables, git reports the cwd as the toplevel.

### [LOW] Host reset ignores the mode and a detached HEAD (carries F13)

**Location:** `_lym/discussion/decision-record.md:158`

**Issue:** D7's ref-moving reset updates the index for every mode, so `--soft` acts as `--mixed`. D6's no-ref reset on a detached HEAD leaves HEAD where it was, while git would move it.

## Rejected

- The bound-breaker lens's LOW on the hook environment: git gives `GIT_INDEX_FILE=<admin>/index.lock` for `commit -a` and also sets `GIT_PREFIX` and `GIT_EDITOR=:`. The handler's probe confirms the facts. But this is a new finding below BLOCKING in an incremental round, the shim deliberately runs `-a`'s hooks after its own stage into the real index, and the deviation breaks no hook flow the record names.
- The existing-paths lens's note on `WorktreeTree` reached from loom and batten: the lens did not verify that it runs in a tent, and raised no finding.
- Duplicates merged into F1: the interactions lens's findings 1, 2 and 6, the bound-breaker lens's findings 1, 3 and 5, and the existing-paths lens's finding 2.
- Duplicates merged into F2: the interactions lens's findings 4 and 5, the bound-breaker lens's finding 2, the existing-paths lens's findings 1 and 3, and the walkthrough lens's finding 3.
- Duplicates merged into F4: the interactions lens's finding 3, the bound-breaker lens's finding 4 and the existing-paths lens's finding 4.
- Duplicates merged into F5: the interactions lens's finding 7, the bound-breaker lens's finding 6 and the walkthrough lens's finding 1.
- Merged into F7: the interactions lens's finding 8 and the walkthrough lens's finding 2.
