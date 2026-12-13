---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: _lym/plan/07-gitshim-run.md#gitshimcli.Command
    summary: The hidden gitshim verb does not carry clihelp.SkipStencilSeedAnnotation. The root pre-run's stencil seed pass therefore runs on every tented git call. It can write and commit the board's stencils in Bolt and start the board's sync child from inside the tent, which breaks D3's rule that a pass-through costs no git process beyond the one it runs.
    fix: "In card 7's The verb paragraph, give `gitshimcli.Command` the annotation `clihelp.SkipStencilSeedAnnotation: clihelp.AnnotationEnabled` beside the internal audience annotation, as creelcli's and claudecli's hot-path commands carry it (cmd/lym/stencilseed.go skipStencilSeed). Add `cmd/lym#TestSkipStencilSeed_HonoursTheAnnotation` under card 7's Edit, with a row asserting that the gitshim command carries the annotation. Also state what the remaining root pre-run steps (logger.MintOrAdoptAndExport, installPauseGate, the seam installs) cost a pass-through, which card 10's latency figure then measures. Checked with validate-plan --overlay: no new blocking finding."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/07-gitshim-run.md#realLookups
    summary: "realLookups and the shim's other git reads (the Rev resolution and the hooks path) run git raw with exec.Command, but PATTERN-gitrepo-client-boundary's declared text allows only gitexec/gitrepo or a pinned raw site. Its tent-shim exception covers the agent's own git and the hooks in the tent, not lym's own reads."
    fix: "In card 7, run the Alias, Repo and IsCommit lookups, the `rev-parse --verify <rev>^{commit}` of a reset's Rev, and the `rev-parse --git-path hooks` read through `gitexec.RunWithEnv(args, dir, nil)` (internal/gitexec/gitexec.go:551). Card 2 makes those spawns resolve the real git through RealGit. List `internal/gitexec#RunWithEnv` under Uses. Keep raw only the pass-through exec of the agent's own argv and the hook runs, which the declared exception names, and say so in the Intent."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/03-fabricengine-host-git-request.md#RunHostGitOperation
    summary: D7 asks the host to read D6's floor again under the round lock and the remote-refs lock. Card 3 passes facts.Floor, read before either lock, into ResetMoving, and the dependency's ResetMoving re-reads only origin's tip. A tracking ref or merge-base floor that moves between the facts and the swap is therefore checked stale, and while the hub's push skip is set that stale floor is all that counts.
    fix: "Move `internal/fabricengine#HostGit.ResetMoving` and `internal/fabricengine#ResetMoveOptions` from card 3's Uses to its Edit. Give `ResetMoveOptions` a floor reader, such as `ReadFloor func() (string, error)`, which `ResetMoving` calls once both try-locks are held, ahead of its origin read; nil keeps today's supplied-floor behaviour for webster-reset. Card 3 passes a reader that repeats the facts' floor read (the tracking ref on the common-dir handle, else the merge base with the parent branch). The test row for an advanced tracking ref then advances only the tracking ref with update-ref, leaving origin's tip where it was. Checked with validate-plan --overlay: no new blocking finding."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/03-fabricengine-host-git-request.md#HostGit.StageUpdate
    summary: Card 3 defines StageUpdate as Stage with StageUpdateIntoIndex in place of StageIntoIndex. It lists HostGit.Stage only under Uses, so the card either copies the dependency's whole Stage body (index.lock creation, the no-follow copy, the gitlink checks before and after, the stage hook, replaceIndex, the lock release) or edits Stage without listing it.
    fix: "Move `internal/fabricengine#HostGit.Stage` from card 3's Uses to its Edit. Have Stage and StageUpdate share one body that takes the index add to run (StageIntoIndex or StageUpdateIntoIndex), so the lock, copy, checks and rename stay written once. Checked with validate-plan --overlay: no new blocking finding."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/02-gitexec-real-git.md#gitCommandLine
    summary: "Card 2 has gitCommandLine answer the resolved git path in place of \"git\". It ignores the program parameter the dependency's card 2 adds: RunWrapped passes the wrapper (lym tenter run) as the program, so swapping that program for RealGit's answer would break every wrapped host-git run."
    fix: "In card 2's Intent, resolve through RealGit only the program `runAttempt` passes, the plain \"git\". The resolution goes in `runAttempt` before it calls `gitCommandLine`, or in `gitCommandLine` only when program is \"git\". Say that a wrapped run's program and its freeze line keep the wrapper unchanged, and that inside the wrapper git resolves from the host's PATH, which holds no shim."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/04-strandbroker-git-rules.md#callerScope.decideGit
    summary: "D6's prime refusal, with the host shell as its way forward, is reached only by an orchestrator caller. Any other prime strand has no slug, so newCallerScope refuses it first with RuleCaller, whose way forward (ask from the orchestrator or a task strand) is wrong for git. The card's prime rows name no caller."
    fix: "In card 4, for VerbGit answer RuleGitPrime with its host-shell way forward for every caller placed in the prime, ahead of newCallerScope's slug check (internal/strandbroker/decide.go newCallerScope). Build TestDecide's prime rows with an orchestrator caller and with a non-orchestrator prime strand."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/06-gitshim-reading.md#Read
    summary: Card 6 reads only -C, -c, --git-dir, --work-tree, --namespace, the pager and replace options and the pathspec options, and says nothing of git 2.53.0's other global options. --config-env, which is -c's twin, would let a forwarded subcommand pass with config overrides, and --no-optional-locks, --no-advice, --no-lazy-fetch, --bare, --exec-path and --attr-source could be taken for the subcommand. A forwarded form would then pass to the real git instead.
    fix: "In card 6's Reading paragraph, list every global option git 2.53.0 takes ahead of the subcommand. Skip the neutral ones (--no-optional-locks, --no-advice, --no-lazy-fetch, -p/--paginate, -P/--no-pager, --no-replace-objects). Treat --config-env like -c, refused on a forwarded subcommand. Refuse --bare, --exec-path and --attr-source on a forwarded subcommand, and pass any option the shim does not know. Add TestRead rows for `--no-optional-locks commit -m x` forwarded and `--config-env=k=V commit -m x` refused."
  - id: F8
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/03-fabricengine-host-git-request.md#gitrepo.Repo.StageUpdateIntoIndex
    summary: Card 3 bundles two new public gitrepo methods (StageUpdateIntoIndex, HasUnmergedEntries) and their boundary pin into the fabricengine card. The rubric gives a package's public surface used across packages a card of its own; the dependency's plan put its gitrepo plumbing on its own card.
    fix: "With `lym loom insert-card` before card 3, add a gitrepo card that creates `plan:internal/gitrepo#Repo.StageUpdateIntoIndex` and `plan:internal/gitrepo#Repo.HasUnmergedEntries`, edits `cmd/lym#gitrepoPinnedRunBoundMethods` and extends `internal/gitrepo/doc.go`, with a tier1 subtest of the update-mode stage and the unmerged read. Card 3 then lists both methods under Uses and the new card under After."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: docs/overview.md:432
    summary: "docs/overview.md describes what cards 4, 7 and 8 change, and no card lists it: line 432 names the broker's four requests, lines 789-791 list the shipped agent policy's placeholders, which lack git_shim_dir, and the package tree at lines 401-432 has no internal/gitshim or internal/gitshimcli."
    fix: "Add `docs/overview.md` under Edit on card 4 (the request set gains git), card 7 (two tree lines for internal/gitshim and internal/gitshimcli) and card 8 (the placeholder list gains git_shim_dir, granted [read, exec]), each naming its passage in the Intent. Checked with validate-plan --overlay: no new blocking finding."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/05-broker-git-verb.md#serveDaemon
    summary: "Card 5 says the daemon's other git calls only read once StopReflogs is on, but the daemon commits the hub's event record in Bolt through daemonOptions' RecordEvent (boardengine.RecordEvents). Those commits also run with core.logAllRefUpdates=false."
    fix: "In card 5's No reflog through a link paragraph, replace the read-only claim: the switch also covers the daemon's Bolt event-record commits, which then create no new reflog and still append to one that exists. Name that as the accepted effect, or turn the switch on only around the git verb's run, if StopReflogs's restore is safe under concurrent exchanges (unverified: the dependency's StopReflogs is a process-wide switch with one restore)."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/04-strandbroker-git-rules.md#callerScope.decideGit
    summary: "RuleGitInProgress's rebase way forward cannot be reached for a commit or a ref-moving reset: git detaches HEAD during a rebase, and RuleGitHead comes first, so the caller gets git switch mid-rebase."
    fix: "In card 4's rule list, test InProgress before the HEAD rule for a commit or ref-moving reset, or have RuleGitHead defer to the rebase message when InProgress names rebase-merge or rebase-apply. Point TestDecide's in-progress row at a rebase too."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/04-strandbroker-git-rules.md#callerScope.decideGit
    summary: "The input card 4 names for RuleGitRequest's non-commit target, a commit the tent's object store holds and the code store does not, cannot occur. A linked worktree shares the code store's objects, and the shim refuses GIT_OBJECT_DIRECTORY on a forwarded subcommand."
    fix: In card 4, name a hand-made Client.Git request carrying an id the code store lacks as the input that reaches this refusal.
  - id: F13
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/05-broker-git-verb.md#Handler.gitFacts
    summary: Serve calls gitFacts, which opens a HostGit (a stage directory, a tenter check start, the fact reads), before Decide scopes the caller. A caller Decide would refuse still opens the host git, and a missing host-git policy is answered ahead of the caller refusal.
    fix: "In card 5, run the caller's scope (newCallerScope through a pure pre-check that decide.go exposes) and the prime check before gitFacts opens anything, and answer their refusals with nothing opened."
---

### [BLOCKING] The gitshim verb runs the root pre-run's stencil seed on every git call

**Location:** `_lym/plan/07-gitshim-run.md`, The verb
**Issue:** `cmd/lym/main.go`'s root `PersistentPreRunE` calls `seedStencils(cmd)` for every Runnable command.
`cmd/lym/stencilseed.go` returns early only for a command that carries `clihelp.SkipStencilSeedAnnotation`.
Otherwise it resolves the hub from the cwd and runs `seedStencilsAt`, which writes the board's stencils and deployed specs, commits them in Bolt and starts `boardengine.SpawnSync`.
Its own comment warns that a long-lived process could reach `fabricengine.Bolt.PullThenCommitWritten` and commit in the hub.
Card 7 gives `gitshim` only the internal audience annotation, "as `broker-run` carries".
Every `git status` an agent runs would then go through that pass inside the tent.
That contradicts D3 ("passes to the real git with no extra git process") and card 7's own claim that the verb grants nothing the session lacks.
`cmd/lym/stencilseedgate_test.go`'s `TestSkipStencilSeed_HonoursTheAnnotation` pins this annotation for the creel and reed hot paths.

### [BLOCKING] The shim's own git reads bypass gitexec

**Location:** `_lym/plan/07-gitshim-run.md`, Run
**Issue:** `realLookups` runs `git config --get`, `git rev-parse --git-common-dir --show-toplevel --show-prefix` and `rev-parse --verify` "with `exec.Command`".
The reset's Rev resolution and the hooks-path read are raw as well.
`PATTERN-gitrepo-client-boundary`, by its declared text, routes running git "via gitexec/gitrepo, raw if pinned".
The exception names only "tent shim: agent git, hooks in-tent".
These reads are lym's own git, so they fall outside the exception, and the card neither pins them nor states a reason.
`gitexec.RunWithEnv` exists (`internal/gitexec/gitexec.go:551`), and card 2 makes it resolve the real git outside the shim root.

### [MEDIUM] The ref-moving reset does not re-read D6's floor under the locks

**Location:** `_lym/plan/03-fabricengine-host-git-request.md`, The run
**Issue:** D7 says: "Once both are taken, … the host reads the floor again: D6's floor and origin's tip for the branch".
Card 3 passes `ResetMoveOptions{Floor: facts.Floor}`.
The dependency's added entry "ResetMoving takes its floor from the caller" and its card 7 read only origin's tip under the locks, and take the floor as a value.
So D6's floor (the tracking ref, or the merge base with the parent) is the one read before the locks.
With the hub's push skip set, no origin read happens and the stale floor alone counts.
The card's test row "origin's tracking ref advanced past the target between the facts and the swap" passes only when origin's tip moved too.

### [MEDIUM] StageUpdate is Stage again with no Edit on Stage

**Location:** `_lym/plan/03-fabricengine-host-git-request.md`, The run
**Issue:** `StageUpdate` "is `Stage` with `StageUpdateIntoIndex` in place of `StageIntoIndex`: the same `index.lock`, copy, gitlink checks before and after, and rename".
The dependency's `Stage` (its card 7) holds that whole sequence and calls `StageIntoIndex` directly.
Card 3 lists `HostGit.Stage` only under Uses, so the sequence is either written twice or changed in an unlisted target.

### [MEDIUM] Card 2's resolution ignores the dependency's program parameter

**Location:** `_lym/plan/02-gitexec-real-git.md`, Intent
**Issue:** The dependency's card 2 re-signs `gitCommandLine` to take the program beside the argument list: `runAttempt` passes `git`, and `RunWrapped` passes the wrapper that `lym tenter run` starts.
Card 2 says the unfrozen answer "is the resolved path in place of `"git"`" and the frozen one is "`lym tenter freeze -- <resolved path> <args>`".
It never mentions the program parameter, so applied as written it replaces the wrapper of every host-git run with a git path.

### [MEDIUM] Prime strands other than the orchestrator never reach RuleGitPrime

**Location:** `_lym/plan/04-strandbroker-git-rules.md`, The rules
**Issue:** Kept from the guard-reach lens.
`newCallerScope` (`internal/strandbroker/decide.go`) refuses `!orch && name.Slug == ""` with `RuleCaller` before the verb switch.
So a non-orchestrator strand in the prime is told to "ask from the orchestrator or from a strand of a task worktree", while D6 names the operator's host shell for every operation in the prime.

### [MEDIUM] Global options outside card 6's list are unspecified

**Location:** `_lym/plan/06-gitshim-reading.md`, Reading (D3)
**Issue:** Card 6 lists the global options it reads and says nothing of the rest.
`--config-env=<k>=<env>` sets config exactly as `-c` does, and D4 refuses `-c` on a forwarded subcommand.
Read as a subcommand name, it would cost an alias lookup and pass.
`git --no-optional-locks commit -m x` would pass the same way instead of forwarding.
D4's refused list is a message aid, but D4's forwarded forms are not, and a common neutral option should not turn a forwarded commit into a pass-through.

### [MEDIUM] Card 3 bundles gitrepo's public methods

**Location:** `_lym/plan/03-fabricengine-host-git-request.md`, Create
**Issue:** `Repo.StageUpdateIntoIndex` and `Repo.HasUnmergedEntries` are exported methods of `internal/gitrepo`, pinned in `cmd/lym/gitrepoboundary_test.go` and called from `fabricengine`.
The rubric's granularity rule gives such public surface its own card.
The decision record's scope counts `internal/gitrepo` as its own package of about 150 lines.

### [LOW] docs/overview.md goes stale

**Location:** `docs/overview.md:432`
**Issue:** Kept from the repo-invariants lens, merged with the affected-set lens's first finding: the broker's four requests, the shipped policy's placeholder list and the package tree all change with cards 4, 7 and 8, and no card lists the file.

### [LOW] The daemon's StopReflogs claim misreads the daemon's own git

**Location:** `_lym/plan/05-broker-git-verb.md`, No reflog through a link
**Issue:** "the daemon's other git calls read only".
But `internal/creelcli/daemon.go`'s `daemonOptions` sets `RecordEvent` to `boardengine.RecordEvents`, which commits the hub's event record, as the root pre-run's comment "Every event append commits the hub's event record" says.

### [LOW] The rebase way forward is shadowed by the HEAD rule

**Location:** `_lym/plan/04-strandbroker-git-rules.md`, The rules
**Issue:** Kept from the guard-reach lens: a rebase detaches HEAD, and `RuleGitHead` comes first in the card's list.

### [LOW] The named input for a non-commit target cannot occur

**Location:** `_lym/plan/04-strandbroker-git-rules.md`, The rules
**Issue:** Kept from the guard-reach lens.
The agent policy grants the code store's `objects` to the worktree, which shares them, so no commit exists in the tent's store that the code store lacks.

### [LOW] gitFacts opens the host git before the caller is scoped

**Location:** `_lym/plan/05-broker-git-verb.md`, The handler
**Issue:** Kept from the guard-reach lens.
`Serve` reaches `newCallerScope` only inside `Decide`, after card 5's `gitFacts` has run `OpenHostGit`, which makes a stage directory and starts tenter.

## Rejected

- affected-set's second finding (the tier-2 rig's tented starts would bypass `forAgent`): the rig's `startTented` (`internal/creelcli/smoke_broker_test.go:370`) runs no tenter, only the tent mark. The rig's shuttle-launched strands go through `forAgent`, which card 8 makes fill `git_shim_dir` for any policy that declares it.
- Focus question on the stage sweep at daemon start: the dependency's card 16 carries it (`SweepHostStageDirs` in `serveDaemon`), so no card here owes it.
- Focus question on the slug: `strandbroker.Worktree.Slug` is the worktree's base name (`handlerfacts.go` `hubWorktrees`), the same name `lymcwd.NamedWorktree` resolves, so card 3's `l.WorktreeName` matches it.
- Focus question on the fact reads running a filter: `check-ignore`, `ls-files -s` and `ls-files --unmerged` read the ignore rules and the index alone. The guard-reach lens's probe on git 2.53.0 showed that a pathspec inside a nested repository runs no filter.
- Focus question on the broker serving exchanges one at a time: `creelengine/server.go`'s `accept` serves each connection in its own goroutine, so a git operation stalls no other verb.
- Focus question on the tenter tag: it is not recorded yet, but the added entry "The shim grant comes through tenter's lym-agent test data" leaves the version to card 8. tenter v0.4.0's test data has no `git_shim_dir`, so the bump waits on that tag.
- Focus question on `tenterPath`: it is the lym binary that runs tenter (`tenting.Look` answers `selfexec.LymBinary` outside tests), the one cards 8 and 9 key the shim directory with.
- Focus question on the raw git spawns outside `gitexec`: only the test kits (`gitkit`, `hubforge`) spawn `git` raw. `lymcwd` resolves the toplevel in-process, so no in-tent raw spawn writes the code store.
