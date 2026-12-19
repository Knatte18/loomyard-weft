---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/clone.go:391
    summary: cloneRepo now writes the stores' gc.auto and maintenance.auto keys through git clone --config, which PATTERN-fabric-boundary reserves to housekeeping.go alone
    fix: "In internal/fabricengine/clone.go, restore the clone call to `gitrepo.CloneQuery{}` and drop the comment above it. Then delete the `Config` field and its `--config` loop from `CloneQuery` and `Clone` in internal/gitrepo/setup.go; clone.go is the field's only user (grep for `CloneQuery{` shows recordsprobe.go and resetsubpathcheck.go pass no Config). Remove the `CloneQuery` bullet from _lym/landing/summary.md's What changes. Topology.Add's existing disableStoreAutoGC keeps writing the keys on the first add, as the pattern states."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: handler
    location: _lym/landing/summary.md#Design decisions
    summary: "The Done-when bar is unmet: one pair add goes from 49 to 33 git processes against the at-most-half bar of 24, and no Added after Discussion entry or ruling relaxes it"
    fix: "The bar is 24 or fewer census processes for one AddPair; the branch starts from 49 and reaches 33. The summary names the rest, the tracking-ref write with its reflog and the upstream config writes of each push, and I verified no candidate that reaches 24 without in-process ref and config writes. The run's parent picks one: accept 33 with a ruling recorded through lym loom decision rule, or keep the bar and have the branch make the tracking-ref and upstream-config writes of a first push in process, under the remote-refs lock, which PATTERN-gitrepo-client-boundary must then allow."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/fabricengine/spawn.go#SpawnPairPush
    summary: The goal's first Change bullet, folding the pair add's two pushes into one, is not built, and the drop is recorded only in the summary
    fix: "The bullet's premise does not hold: the code store and the records store are two local repositories in both hub layouts (PATTERN-single-repo-hub keeps the two-repository local geometry), and one git push sends from one object store. The run's parent picks one: rule the bullet dropped with lym loom decision rule, or name another fold it meant, such as one transport per store with the push children shared, for a later round to build."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/fabricengine/add.go#readBranches
    summary: The goal's ask to drop the ls-remote where the add just made the branch is not built; the summary keeps both origin probes on every add
    fix: "The summary's reason is that the probes find a branch a removed pair left on origin, which a locally new branch does not rule out, so the probe is needed exactly when the add makes the branch. The run's parent picks one: rule the bullet dropped with lym loom decision rule, or name the case in which the add may skip a probe for a later round to build."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/push.go#DropRemoteTracking
    summary: The new early answers in DropRemoteTracking and headLacksUpstreamInProcess skip the ref-backend check readsInProcess makes, so a reftable store keeps a stale tracking ref and reads as unpushed with no git
    fix: "In internal/gitrepo/push.go, take DropRemoteTracking's skip of `update-ref -d` only when `r.readsInProcess()` holds, so that the condition reads `!r.readsInProcess() || !errors.Is(err, ErrRefNotFound)` around the RefSHA probe. In headLacksUpstreamInProcess, return false first when `!r.readsInProcess()`. readsInProcess is the unexported method of *Repo in internal/gitrepo/inprocess.go. Unverified: no test builds a reftable store, so the fork's reftable HEAD read (`refs/heads/.invalid`) was seen only in a throwaway repository."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md#Figures
    summary: "The fabricengine before and after figures, 5,819 and 5,466, are not the lym gate report tier1 measurement the goal's Also asks for; lym gate report gives 5,060 tier1 git calls for this tree and no tier1 figure from before"
    fix: "In _lym/landing/summary.md's Figures section, replace the last line with the tier1 git_calls that `lym gate report --slug fixture-pair-add-cheap` reports for internal/fabricengine on this tree, 5,060, and state that the report holds no tier1 figure from before the change. Keep 5,819 and 5,466 only if the line names the command and the run that produced them."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/landing.go#landingRunsDone
    summary: For a slug listed more than once in the board file, landingRunsDone keeps the last entry's Ended where the old landingRunDone returned the first match
    fix: "In landingRunsDone's loop over `runs`, set `inFile[run.Slug]` and `done[run.Slug]` only when `slices.Contains(slugs, run.Slug) && !inFile[run.Slug]`, so the first entry decides as before."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/worktreewrites.go#repairMovedWorktreeInProcess
    summary: git worktree repair also rewrites a relative gitdir line of the worktree's .git file as absolute, which the in-process write leaves as it is, against its doc's claim that it writes nothing where git would do more
    fix: "Make repairMovedWorktreeInProcess report false when the worktree's `.git` file names its git dir by a relative path. dotgit reads that line in its unexported readGitFile (internal/dotgit/dotgit.go); export a reader of the line as written from internal/dotgit and use it, since gitrepo does not parse the gitfile itself. If that is not wanted, narrow the doc comment to say a relative `.git` file is left as written."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/post-checkout.sh:121
    summary: $PWD keeps an inherited logical path through a symlink where git rev-parse --show-toplevel gave the physical one, so a symlinked worktree leaf derives another weft sibling and skips the drift warning
    fix: "In internal/fabricengine/post-checkout.sh, set `WORKTREE_ROOT=\"$(pwd -P)\"`. pwd is a shell builtin and starts no git. Reword the comment above it to say the physical working directory names the root."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/post-checkout.sh
    summary: "The comment after the changed root line still says \"git answers an absolute path with no trailing slash\", though the root now comes from the shell's working directory"
    fix: "In internal/fabricengine/post-checkout.sh, change that comment's subject from git to the working directory, for example that the working directory is an absolute path with no trailing slash, so parameter expansion splits it as dirname and basename would."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Figures
    summary: The census table shows hub build alone rising from 55 to 56 git processes, and the summary neither names the added process nor reconciles it with its claim that every change removes git calls
    fix: "site not found — rerun the census of docs/research/git-call-census.md on this branch for TestNewHub's hub build, find the git call the build gained, and name it and its cause in _lym/landing/summary.md's Figures section. If it comes from a changed path, correct that path instead."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: "The blast radius names fabric, but HasUnpushed's new answer reaches boardengine, runpusher, battencli and machinecli, all outside fabric"
    fix: "In _lym/landing/summary.md's Merge danger section, set the line to `**Blast radius:** git`, one word covering every gitrepo caller the diff can break."
---

### [BLOCKING] The clone writes the stores' gc keys outside housekeeping.go

**Location:** `internal/fabricengine/clone.go:391`

**Issue:** PATTERN-fabric-boundary's Store housekeeping says "Only `internal/fabricengine/housekeeping.go` runs `gc` or `repack` on them, ... or writes their `gc.*` and `maintenance.*` keys", and that `Topology.Add` sets them.
`cloneRepo` now writes both keys through `git clone --config autoGCOffSettings`.
No commit carries a `Pattern-Departure:` trailer, and the directive declares no PATTERN change.
That makes this a constraint violation, and the rubric requires BLOCKING for it.

### [BLOCKING] The Done-when bar is unmet

**Location:** `_lym/landing/summary.md#Design decisions`

**Issue:** The goal's Done-when asks that a pair add cost at most half its git processes.
The summary's own census gives 49 before and 33 after, against a bar of 24.
The record holds no `Added after Discussion` entry and no ruling that relaxes the bar.
The summary says what the rest would need: in-process tracking-ref and upstream-config writes.
That is a scope choice for the parent, not a fixer edit.

### [MEDIUM] The two pushes stay two

**Location:** `internal/fabricengine/spawn.go#SpawnPairPush`

**Issue:** The first Change bullet asks to fold the two pushes into one.
The diff changes no push path.
The summary's reason, that the code store and the records store are separate local repositories, holds against PATTERN-single-repo-hub.
That pattern keeps the two-repository local geometry in the one-repository layout too.
The drop still needs the parent's ruling, since the record does not carry it.

### [MEDIUM] The origin probes stay on every add

**Location:** `internal/fabricengine/add.go#readBranches`

**Issue:** The Change bullet asks to drop the ls-remote where the add just made the branch.
The diff leaves both probes in place.
The summary says a probe finds a leftover origin branch of a removed pair, which a locally new branch does not rule out.
The record does not carry this drop either.

### [MEDIUM] In-process early answers bypass the ref-backend check

**Location:** `internal/gitrepo/push.go#DropRemoteTracking`

**Issue:** `readsInProcess` (`internal/gitrepo/inprocess.go`) sends reads to git for a store whose refs are in a backend other than files, and gitrepo's package doc states that rule.
`DropRemoteTracking` trusts `RefSHA`'s not-found, and `headLacksUpstreamInProcess` trusts `HeadRef`, both without that check.
On a reftable store, go-git sees no refs, so:

- the stale tracking ref is never deleted;
- HEAD reads as branch `.invalid` with no merge key, so `HasUnpushed` answers true with no git.

`HasUnpushed`'s callers then push needlessly, boardengine's sync among them.

### [MEDIUM] The fabricengine figures are not the measurement the goal names

**Location:** `_lym/landing/summary.md#Figures`

**Issue:** The goal's Also asks for `internal/fabricengine` tier1 git calls from `lym gate report`, before and after.
The summary gives 5,819 and 5,466 for "git-backed tests" and names no source.
`lym gate report --slug fixture-pair-add-cheap` reports the package's tier1 latest as 5,060 git calls, measured on septim after the branch's commits.
It holds no tier1 figure from before the change.

### [LOW] A slug listed twice in the board file decides differently

**Location:** `internal/fabricengine/landing.go#landingRunsDone`

**Issue:** The old `landingRunDone` returned the first matching run's `Ended`.
The new loop overwrites `done[run.Slug]` on every match, so the last entry wins.
That changes behaviour the goal keeps the same.

### [LOW] The in-process repair does less than git where the .git file is relative

**Location:** `internal/gitrepo/worktreewrites.go#repairMovedWorktreeInProcess`

**Issue:** The fork ran `git worktree repair` in a throwaway repository.
It rewrote a relative `gitdir:` line in the worktree's `.git` file as absolute.
`dotgit.Read` resolves a relative line, so the in-process path accepts it and leaves the file as written.
The doc claims the function writes nothing wherever git would do more.
Fabric's own caller adds the worktree with absolute paths, so today's add is not affected.

### [LOW] The hook's $PWD can keep a symlinked spelling

**Location:** `internal/fabricengine/post-checkout.sh:121`

**Issue:** Go's `os/exec` sets `PWD` to a command's `Dir`.
When that path runs through a symlink and git stays in it as the top level, the shell keeps the inherited logical `$PWD`.
`git rev-parse --show-toplevel` answered with the physical path.
With the worktree leaf itself a symlink, `BASE` differs and the derived weft sibling is another path, so the hook falls silent.
The fork reproduced the differing spellings in a throwaway repository.

### [LOW] The hook's comment still credits git with the root

**Location:** `internal/fabricengine/post-checkout.sh`

**Issue:** The comment over the parameter expansion begins "git answers an absolute path", but no git call produces `WORKTREE_ROOT` any more.

### [LOW] The hub build's added git process is unaccounted

**Location:** `_lym/landing/summary.md#Figures`

**Issue:** The table's first row rises from 55 to 56, while every change the summary lists removes git processes.
The summary does not say which process was added or why.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** `gitrepo.Repo.HasUnpushed` is called from `internal/boardengine/sync.go`, `internal/boardengine/ownerset.go`, `internal/runpusher/targetreads.go`, `internal/battencli/catchup.go` and `internal/machinecli/cli.go`, besides fabric.
The two-way door holds: the diff changes no record format, no config meaning and pushes nothing outward.

## Rejected

- code-affected-set F2, that PATTERN-gitrepo-client-boundary's background was not updated for the in-process registration write: the background reserves to gitexec what "authenticates to a remote or mutates the working tree", and the registration lies in the git dir, not the working tree. The package doc names the write, and no rule sentence turns false.
- code-affected-set F4, that the repair's doc comment names no destruction-gate guard: that bullet of PATTERN-fabric-boundary governs primitives in package fabricengine. The write sits in gitrepo, its caller in `destroy.go` is unchanged, and the doc comment names its own limit: a `.git` entry that names a git dir of this repository alone.
- code-scope 4, that the history read does not go through the in-process reader: this is a constraint conflict, and the constraint wins. PATTERN-gitrepo-client-boundary says a local read runs git "where its walk grows with the history, as a first-parent walk by path or message", and `FirstParentPathCommits` is such a walk. The diff builds the rest of the bullet, one walk per call for every landing the board file lacks. The summary could name the conflict, but leaving it out is no defect of the diff.
- code-scope 6, that the repair is made in process rather than dropped: the goal's aim, no git process for the repair on a just-made worktree, is met, and the placement still needs the registration moved off its staging path.

On the focus's test questions: the diff changes no test file, and the rubric's Changed tests left unrun is `none`.
`TestDropRemoteTracking` drives both the present and the absent branch of the new drop through its repeat call.
`hubforge.AddPair`'s users drive the in-process repair, the skipped drop, the no-upstream answer and the clone.
No existing test or comment now checks something other than what it says.
The fallback branches, the reftable case and the relative-paths setting have no test.
None of them broke before or guards data, so their absence is no finding, beside F5's defect.
