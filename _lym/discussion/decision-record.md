# Decision record — tent-git-writes-via-broker

## Goal

A tented LLM session keeps committing with plain `git`, and still cannot delete the hub's code store or move a branch it does not own.
A `git` shim stands first on the session's PATH:
it passes reads to the real git and sends the code store's writes through creel's strand broker to lym on the host,
which runs them through `internal/gitrepo` under the run's rules.
The tent loses its write grants on the code store's `objects/`, `refs/` and `logs/`,
so the real git called past the shim fails to write there.

## Scope

In:

- The shim: its verb, its script and directory, and its place on a tented LLM session's PATH, on every engine.
- A typed git request in the strand broker, its rules and its host execution.
- The shipped policy `internal/tenting/agentpolicy/grants.yaml`: the code store's write grants dropped and a grant for the shim directory, with tenter's copy and the `go.mod` pin.
- The tent check refusing a start whose tent can still write the code store or the shim directory.
- lym's own git inside a tent bypassing the shim; `lym fabric` verbs that write the code store refusing inside a tent.
- The PATTERN entries, the background files and package docs that state these rules.

Out:

- The records store, Bolt's common dir, keeps its write grants: in-tent `lym board`, `lym loom decision add` and the records commits write it. D11 files the follow-up note.
- Code runs: gate tiers, card verify, verify lines and other code-run confinements get the dropped grants but no shim.
- Remote git in the code store from a tent: fetch, pull and push stay lym's own (refused by the shim, D4).
- Operator sessions of `lym claude run` and `lym claude login` under tenter: they have no pane identity record, so the broker cannot place them (D6's bound).
- Hosts with `shuttle.tenting` off, and hosts off Linux: no shim, no change.

## Decisions

### D1 — The shim and where it stands

A hidden cobra verb `lym gitshim` (new) under the one root in `cmd/lym/main.go` is the shim's code.
Before each tented start and revival, unconfined lym makes sure a shim directory exists for the lym binary it runs: a directory under lym's per-user state directory, named by `internal/lymdirs` and keyed by that binary's absolute path (`selfexec.LymBinary`).
It holds one script `git` that execs that binary with the `gitshim` verb and every argument; lym writes it by rename, so no session reads it half-written, and leaves an existing one unchanged.
The shipped policy gains a placeholder `git_shim_dir` granted `[read, exec]`, filled with that directory; the tent's write grants never cover it.
The tent's environment puts the directory first on PATH for every LLM session the shuttle starts, through the confinement environment that `internal/shuttleengine/tentaccount.go` builds, so both engines get it through the same channel.
The Claude engine's env file, which prepends lym's install directory for the Bash tool in `internal/shuttleengine/claudeengine/command.go`, keeps the shim directory ahead of that directory.
Programs the agent's shells start, such as `go`, `npm` and a repository's own hook runners, inherit the PATH and reach the shim.
Code runs lym starts (gate tiers, `lym gate test` and `lym gate card-verify` children, verify lines, code-run confinements) run with the shim directory removed from PATH.

Rationale: the agent's habit is `git` in its shell, so the shim meets it there; a directory the tent cannot write keeps the shim the one `git` the session finds.
Keying the directory by binary keeps one hub's start from repointing another hub's sessions at a different lym.
Code runs make thousands of git calls in their own temporary repositories, and none writes the code store, so the shim would cost them time for nothing.

Bound: the shim is a convenience, never the boundary.
A session that calls the real git by its full path, clears PATH or starts a process with its own PATH skips it; D8's grants then refuse every write to the code store.
A binary removed while a session it started still runs leaves that session's `git` failing until a revival; a deploy that replaces the binary at the same path keeps the script valid.

### D2 — The real git

The shim runs the real git as the first `git` on PATH outside the shim directory.
Inside a tent, every git spawn of `internal/gitexec`, its version probe, config listing and remote URL read included, resolves git the same way, through one resolver the shim shares, and never reaches the shim.
Raw git spawns outside `gitexec`, such as quarry's delta read reached from `internal/planglyph/`, run reads only and pass through the shim.
Outside a tent nothing changes: no lym process outside a tent has the shim directory on PATH.

Rationale: lym's in-tent git calls carry their own `-c` overrides and argv forms the shim would refuse, and they need no broker (D10).

### D3 — Routing by repository

The shim reads git's global options and the subcommand; a subcommand that is not a git builtin is expanded through the user's `alias.*` config first.
A subcommand outside D4's table passes to the real git with no extra git process.
For a subcommand in the table, the shim resolves the target repository's common dir with one real-git read from the effective directory, after `-C`.
Only the session's code store is routed: the git common dir of the worktree lym launched the session in, which lym hands the session in an `LYM_*` variable, compared by resolved real path.
Every other repository passes through untouched: `.scratch/` repositories, test repositories under TMPDIR, the records worktree and Bolt, and any other checkout.

Rationale: agents build throwaway repositories and drive other checkouts with `git -C`, and those need nothing from lym.

### D4 — The shim's table

In the code store, the shim forwards three subcommands to the broker and refuses a closed list of other write forms; every other subcommand passes through.

- Forwarded:
  - `add` with pathspecs, `-A`/`--all`, `-u`/`--update`, `-q` and `--`;
  - `commit` with `-m` (repeatable), `-F <file>` or `-F -`, `-a`/`--all`, `-q`, `--allow-empty` and `--no-verify`, and the combined short forms such as `-am`, `-qm` and `-qam`;
  - `reset` with `--soft`, `--mixed` or `--hard`, an optional commit, `-q`, and the path form `reset [<commit>] [--] <paths>`.
- Refused, each with its reason and way forward:
  - `commit --amend`, a commit with neither `-m` nor `-F`, a commit given pathspecs (way forward: `git add` the paths, then commit), `add -f`, `add -p`, `add -i`, `add -e`, `add -N`, and any other flag on a forwarded subcommand;
  - a forwarded subcommand given a `-c` global option, or run with `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_OBJECT_DIRECTORY` or `GIT_COMMON_DIR` set;
  - a forwarded subcommand run with `-C` into another checkout of the code store, naming that checkout as outside the session's worktree;
  - the write forms of `branch`, `tag`, `stash`, `worktree`, `notes`, `reflog`, `symbolic-ref` and `checkout`/`switch` that create a branch;
  - `update-ref`, `merge`, `rebase`, `cherry-pick`, `revert`, `am`, `fetch`, `pull`, `push`, `gc`, `repack`, `prune`, `pack-refs`, `maintenance`, `replace`, `filter-branch`, `commit-tree`, `write-tree`, `mktree`, `mktag`, `hash-object -w`, and `apply` with `--index` or `--cached`.
- The shim reads a `-F` file or stdin itself, inside the tent, and sends the text; the host reads no file the agent names.
- Before forwarding a commit without `--no-verify`, the shim runs the repository's `pre-commit` and `commit-msg` hooks inside the tent, as git would, and stops on a hook's failure; git commands those hooks run reach the shim in turn.

A refusal exits non-zero with a message naming the form, the reason and the way forward: a commit in place of a stash, lym's run for merges, fetches and pushes, the host shell for the rest.

Rationale: in the recent transcripts, commits are almost all `-m`, `-F` and `-am`, stages are paths and `-A`, and resets are few and mostly `--hard`.
The entry lists `branch`, `tag` and `update-ref` among the forwarded writes; the table refuses them outright, since no run writes a ref other than its own branch, which `commit` and `reset` already move, and the transcripts show no ref writes by those forms.
Running the gating hooks in the tent keeps a repository's commit checks working while the host runs none.

Bound: the refused list is a message aid.
A write form it misses passes to the real git and fails on D8's grants with git's own permission error.
Every form that writes only the worktree, the index and the worktree's own admin dir, such as `rm`, `mv`, `restore`, `checkout -- <path>` and `checkout --detach`, passes through and works as today.
The shell guard's `amend` row refuses `--amend` in the agent's shell; the shim's refusal covers programs the guard does not see.
`post-commit` and the other non-gating hooks do not run for a brokered commit.

### D5 — The broker's git request

creel's daemon gains one broker verb for git, beside `start`, `list`, `end` and `relaunch`, carrying one typed operation:

- stage: a directory relative to the worktree root, pathspecs, and all or update mode;
- commit: the message text and the all and allow-empty switches;
- reset: the mode, the target commit id the shim resolved, and paths for the path form.

The request carries no argv, environment, config or file name.
The daemon runs the operation itself and answers with git's exit status, stdout and stderr, which the shim prints and exits with.
The exchange is bounded by creel's keep-warm cap as every broker exchange is.
An exchange that passes the cap after the daemon accepted fails with a message saying the operation may have landed and naming `git log` and `git status` to check before a retry.
A daemon that does not answer is met by creel's client retry and its failure naming the dobby and the host shell's creel start;
the shim never falls back to the real git for a forwarded subcommand.

Rationale: a typed request keeps what reaches the host closed, and a git operation is short enough to answer in the exchange.

Bound: the message and the pathspecs are caller text.
lym writes the message into a commit object and hands the pathspecs to `git add` after `--`, and neither reaches a pane, a shell or a config key.

### D6 — Placement and rules

The broker places the caller by its kernel credentials and its pane's identity record, as for every broker request, and acts only in the worktree that record names.
The caller's own branch is the branch lym gave that worktree, read from lym's own records: a task worktree's task branch, a beam or prime worktree's own branch; never from HEAD.
`Decide` in `internal/strandbroker/decide.go` stays pure over the facts the handler gathers, and refuses:

- a directory outside the caller's worktree;
- a stage whose paths to take include an embedded repository or gitlink: a directory below the worktree root holding a `.git` entry;
- a commit or a ref-moving reset while HEAD is not a symbolic ref to the own branch, or while a merge, rebase, cherry-pick or revert is in progress in the worktree's admin dir;
- a ref-moving reset whose target does not contain the branch's floor, or is neither an ancestor of the branch's tip nor in the branch's reflog;
  the floor is the tip of the branch's origin tracking ref, or its merge base with its parent branch when no tracking ref exists, and a reset with no floor found refuses;
- a pathspec that git resolves outside the worktree.

Stages and path-form resets move no ref, so the HEAD, in-progress and floor rules do not apply to them.
Each refusal names its rule and the way forward.

Rationale: the entry asks lym to refuse another branch's refs, a deletion and a rewrite of pushed history;
a run's agent writes only its own branch forward, and may rewind or redo only its own unpushed commits.
An embedded repository's own config can name a filter that the host's `git add` would run unconfined (`internal/gitexec/doc.go` states a nested repository's filter driver still runs), so the host never stages one.

Bound: the floor and the reflog are trustworthy only while the tent cannot write `refs` and `logs`, so D6's reset rule holds once D8 is in force, and the two land together.
An operator's `lym claude run` or `lym claude login` session has no pane identity record; the broker refuses it, naming the host shell, so such a session commits from a host shell.

### D7 — Host execution

The daemon runs each operation through `internal/gitrepo` methods over `internal/gitexec`, the paths lym's runs commit through, adding a method where the operation has none.
No host git command follows the worktree's HEAD or reads its in-progress state:

- a commit writes a tree from the worktree's index, makes a commit whose sole parent is the own branch's tip the facts read, and moves the own branch's ref by compare-and-swap from that tip;
- a ref-moving reset moves the own branch's ref by compare-and-swap from the tip the facts read, then updates the index, and for `--hard` the worktree, from the target tree;
- a stage runs `git add` in the worktree with the request's pathspecs after `--`.

A ref that moved since the facts were read fails the swap, and the operation answers non-zero with nothing changed.
Every host git child takes lym's hooks directory and has the program-running keys overridden, as for every git lym runs.
The commit's identity is the operator's git config, which the tented session's own commits read today.
The agent's environment is not carried, and no hook of the repository runs on the host.
The daemon logs one line per operation served, naming the caller, the operation and the outcome.

Rationale: the worktree's admin dir stays writable to the tent (D8), so HEAD, `MERGE_HEAD` and the like can change between the check and the run; naming the ref and its old value closes that gap.
tenter's freeze is no guard here: it holds a start only under a policy with a `git_check` section, which the shipped policy lacks.

### D8 — The grants

`internal/tenting/agentpolicy/grants.yaml` drops the `git-objects`, `git-refs` and `git-logs` grants, so the code store's common dir is read-only inside the tent;
the worktree's own admin dir keeps `[read, write]`, so the index and HEAD stay the session's.
It gains the `git_shim_dir` placeholder and its `[read, exec]` grant, and its header's list of what a session can still reach drops the code store's refs and objects and keeps the records store's.
The policy must parse to the same policy as tenter's `cli/testdata/lym-agent/grants.yaml` at the tenter version `go.mod` requires (`TestAgentPolicy_MatchesTenterLymAgentTestData` in `internal/tenting/agentpolicy_test.go`),
so the change lands with a `go.mod` bump to a tenter version whose test data holds the same change.
The operator copies the new policy into `_tenter/` and approves it with `lym tenter approve` from a host shell; no lym program writes `_tenter/`.

Rationale: the grant is the backstop the entry asks for; Landlock refuses a write under a `[read]` grant whatever program makes it.

### D9 — The start check

The tent check run at each launch, revival and code-run confinement, `tentGuards` in `internal/shuttleengine/tenterreach.go`, probes the code store's `objects`, `refs` and `logs` and the shim directory for writing.
A tent that can write any of them refuses the start, naming the way forward: copy the shipped policy into `_tenter/` and run `lym tenter approve` from a host shell.

Rationale: an approved policy older than this change would leave the backstop silently missing.
Tenting is off by default and on only for the trial hub `lyt`, so a refusal until the operator re-approves stops no hub that runs today.

### D10 — lym's own code-store writes inside a tent

No lym verb that writes the code store runs inside a tent.
The in-tent verbs agents run, gate, card verify, the farm path, loom records, board and creel, write nothing there; the drivers that write it run on the host through the broker's gated kinds, and batten's arm refuses inside a tent.
The `lym fabric` verbs that write the code store, under `internal/fabriccli/`, refuse inside a tent at the tent mark (`tenting.Inside`), naming the host shell.

Rationale: after D8 those verbs would fail on a permission error midway; a refusal before any git call names the way forward instead.

### D11 — The records store's writes

The run files a board note in the project `closed-area`, titled to route a tented session's records and board git writes through the broker,
naming Bolt's common dir's `objects`, `refs` and `logs` grants as the gap D8 leaves.

Rationale: in-tent lym writes that store daily, so closing it routes lym's own verbs, a design of its own.

## Constraints

- `PATTERN-strand-broker`: the broker places the caller by credentials and identity record, never by a name it sends; D5 adds a request kind that carries caller text, which the entry's change in `## PATTERN changes` states.
- `PATTERN-gitrepo-client-boundary`: the host runs git only through `gitexec` and `gitrepo`; lym never runs `git add -f`, which is why D4 refuses `add -f`.
- `PATTERN-tent-exits`: the github route allows no `git-receive-pack`, so a push from a tent fails today; D4's refusal of `push` changes no exit.
- `PATTERN-refusal-way-forward`: every shim, broker and `lym fabric` refusal names its way forward.
- `PATTERN-fabric-boundary`: the daemon's git runs on the code store through `gitrepo` and touches no records store; fabric gains no knowledge of creel.
- tenter at the pinned version (`v0.3.1-0.20261213122609-6fcfd55c1e04`): a grant's access is a Landlock allow-list of `read`, `write`, `exec`, `ioctl` and `connect`, so dropping a grant takes its writes away; `read_only` mounts need the namespaces layer and are not used here.
- git 2.53.0 on the host: a linked worktree keeps HEAD, the index and its own reflog in its admin dir under `<common>/worktrees/<name>`, and writes the common dir's `objects`, `refs` and `logs` on a commit, a stage of new content and a ref-moving reset (the shipped policy's comment on its git grants states the same).

## Auto-mode assumptions

- Code runs get the grants without the shim (D1).
- `stash` is refused in the code store, since `refs/stash` is shared by every worktree of the store (D4).
- `fetch` and `pull` are refused in the code store (D4).
- The shim runs the gating commit hooks inside the tent (D4).
- The start check refuses an old approved policy rather than warning (D9).
- The records store goes to a note (D11).

## Open risks

- D8 needs tenter's `cli/testdata/lym-agent/grants.yaml` to hold the same grant change at a tenter version the run can pin.
  That change is in tenter's repository, no entry of this board; the run's parent asks the tenter hub's orch for it before the Weave row reaches D8's card.
  The note `autorun-files-read-only-policy` waits on a tenter test data change of its own, so the parent may send both in one request.
- D9 refuses every tented start on `lyt` from this landing until the operator re-approves `_tenter/`, while `area-trial-lyt` runs its steps;
  the parent decides whether to time the landing with the trial.

## Acceptance criteria

- A tier-0 broad table test of `Decide` covers the git request: a commit on the caller's own branch allowed; refusals for a detached HEAD, another branch, an operation in progress, a directory outside the worktree, a stage reaching an embedded repository, a reset below the floor, a reset to a commit outside the branch's history and reflog, and a reset with no floor; a stage and a path-form reset allowed on a detached HEAD (D5, D6).
- A tier-0 broad table test of the shim's reading covers argv to pass, forward or refuse: each forwarded form of D4 with its typed operation, `-C` routing, an alias, a repository other than the code store passing through, a refused write form, `--amend`, a commit with pathspecs, `-c` and a location variable on a forwarded subcommand (D3, D4).
- A host-execution test of the commit and reset operations on a real repository, the tier the `gitrepo` tests of commits run in: with the worktree's HEAD rewritten to another branch between the facts and the run, the operation moves no ref but the own branch, or fails the swap and changes nothing; a commit with a planted `MERGE_HEAD` makes a one-parent commit (D7).
- The tier-1 `TestAgentPolicy_MatchesTenterLymAgentTestData` passes at the bumped tenter version, and a tier-1 test of the shipped policy finds no grant writing the code store's `objects`, `refs` or `logs` and the shim directory granted read and exec only (D8).
- The tier-0 test of the tent check refuses a tent that can write the code store's `refs` or the shim directory, with the message naming `_tenter/` and `lym tenter approve` (D9).
- A tier-2 end-to-end test on a real reed server and creel daemon: a tented strand's `git add` and `git commit -m` in its worktree land one commit on its branch through the broker, with the daemon's log line naming the operation; its `git branch -D` and `git update-ref` in the code store are refused by the shim; a `git commit` in a repository under its `.scratch/` passes through; a failing `pre-commit` hook stops its commit (D1, D3, D4, D5, D7).
- The tier-1 tenter-driven test of the start's grants: under the shipped policy, the real git called by its full path inside a tented start fails to write a ref of the code store, and a write to the worktree's own index succeeds (D8).
- A tented `lym fabric commit` refuses before any git call, naming the host shell; the broad test of the in-tent refusals holds it (D10).
- Inside a tent, `internal/gitexec`'s spawns resolve a git outside the shim directory, held by a `gitexec` test of the shared resolver with a shim directory first on PATH (D2).
- Figure: the added latency of the shim on a pass-through `git rev-parse HEAD` in a task worktree, and on a brokered `git commit -m` of one changed file, each the median of 20 runs against the real git, measured in a tented task worktree of the run's own hub with the daemon's log line showing each commit went through the broker, stated in `lym gitshim`'s package doc (D1, D5).
- Review: the `closed-area` note D11 names exists on the board, naming Bolt's common dir grants (D11).
- Review: `internal/gitexec/doc.go` states that git inside a tent is the real git outside the shim directory, and `pattern/PATTERN-gitrepo-client-boundary.md` says the same where it says a process inside a tent runs git itself (D2).
- Review: `internal/tenting/agentpolicy/grants.yaml`'s header and its git grants' comment state the code store read-only inside a tent and the records store still writable (D8).
- Review: `pattern/PATTERN-strand-broker.md` gains a section for the git request, its closed operations and the caller text it carries, and `pattern/PATTERN-tent-git-writes.md` (new) states D1 to D10's rules with the tests that hold them, the `lym claude run` bound included (D1, D3, D4, D5, D6, D7, D9, D10).

## PATTERN changes

- `PATTERN-tent-git-writes` — adds: Writing the code store's git from a tent: only a typed broker op from lym's git shim, first on a tented session's PATH, run by lym on the host in the caller's worktree on its own branch, never below its pushed tip; the tent holds no write grant on its objects, refs or logs. (test)
- `PATTERN-strand-broker` — changes: Reaching reed's tmux server or code-store git from a tent: via creel daemon's strand broker, for the caller its pane's identity record names; strand requests carry no caller text, keys or command line; a tent reaching a tmux socket or writing its guard directories is refused. (test)

## Notes for the plan writer

- The broker's verb set is extended in `internal/creelengine/broker.go` and the handler in `internal/strandbroker/`; the client side sits beside `strandbroker.Client`'s other methods.
- `websterengine`'s mid-merge refusal in `internal/websterengine/gitwrap.go` reads the in-progress state D6 refuses on.
- `internal/claudecli/machine.go` builds the tent for `lym claude run` outside `tentaccount.go`'s environment, which is why those sessions get no shim.
