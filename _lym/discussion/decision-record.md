## Goal

Send a tented session's git writes through a git shim and a typed broker request

Takes: From `tent-git-host-runs`: the own-branch `fabricengine` verbs, the stage against a private index copy, the host-git confinement and its refusal, the slug-only pair branch read, and `LYM_CODE_STORE` and `LYM_WORKTREE` in the tent's environment. The record's D1, D2, D4 and D5 whole; D3's routing in the shim; D6's placement, the `Decide` rules for the git request and the prime refusal; D7's steps the broker alone needs: the round lock and remote-refs lock tried before a ref-moving reset's swap with the floor and origin's tip read again, the detached-HEAD write as a no-follow host file write, and the daemon's one log line per operation.
Delivers: The hidden `lym gitshim` verb and its per-binary shim directory under a `lymdirs` shim root, written by rename before each tented start and revival and put first on PATH through `tentaccount.go` and ahead of lym's install directory in the Claude env file; the shim directory stripped from PATH for every code run at `tenting.Confinement`; the one real-git resolver that `gitexec`'s spawns and the shim share; the shim's table, routing, hook runs and pathspec rewrite; creel's `git` broker verb with stage, commit and reset, its per-verb after-accept message, `Decide`'s git rules and the handler's facts; a `gitrepo` method taking the push round lock outside a push; `PATTERN-gitrepo-client-boundary` and `internal/gitexec/doc.go`.
Exports: `lym gitshim` (caller: the shim script this part writes). `strandbroker.Client.Git` and the `git` broker verb (caller: the shim, in this part). The shared real-git resolver (callers: `gitexec` and the shim, in this part). The round-lock `gitrepo` method (caller: the broker's ref-moving reset, in this part). The shim root and per-binary directory in `lymdirs` (callers: the tented start in `shuttleengine` and the code-run PATH strip in `tenting`, in this part).

## Scope

The part changes these packages:

- internal/gitshim (about 1700 changed lines)
- internal/gitshimcli (about 60 changed lines)
- cmd/lym (about 10 changed lines)
- internal/gitexec (about 220 changed lines)
- internal/shuttleengine (about 120 changed lines)
- internal/shuttleengine/claudeengine (about 30 changed lines)
- internal/tenting (about 60 changed lines)
- internal/creelengine (about 60 changed lines)
- internal/strandbroker (about 900 changed lines)
- internal/fabricengine (about 500 changed lines)
- internal/gitrepo (about 150 changed lines)
- internal/creelcli (about 80 changed lines)
- internal/lymdirs (about 20 changed lines)
- pattern (about 30 changed lines)

## Decisions

### D1 — The shim and where it stands

A hidden cobra verb `lym gitshim` (new) under the one root in `cmd/lym/main.go` is the shim's code.
Before each tented start and revival, unconfined lym makes sure a shim directory exists for the lym binary it runs:
a directory under the shim root, one per-user directory under lym's state directory named by `internal/lymdirs`,
keyed by that binary's absolute path (`selfexec.LymBinary`).
It holds one script `git` that execs that binary with the `gitshim` verb and every argument.
lym writes it by rename, so no session reads it half-written;
it rewrites an existing script whose content differs from the one it would write, and leaves an equal one unchanged.
The shipped policy gains a placeholder `git_shim_dir` granted `[read, exec]`, filled with that directory; the tent's write grants never cover it.
The tent's environment puts the directory first on PATH for every LLM session the shuttle starts, through the confinement environment that `internal/shuttleengine/tentaccount.go` builds, so both engines get it through the same channel.
The Claude engine's env file, which prepends lym's install directory for the Bash tool in `internal/shuttleengine/claudeengine/command.go`, keeps the shim directory ahead of that directory.
Programs the agent's shells start, such as `go`, `npm` and a repository's own hook runners, inherit the PATH and reach the shim.
Code runs lym starts (gate tiers, `lym gate test` and `lym gate card-verify` children, verify lines, code-run confinements) run with the shim directory removed from PATH.

Rationale: the agent's habit is `git` in its shell, so the shim meets it there; a directory the tent cannot write keeps the shim the one `git` the session finds.
Keying the directory by binary keeps one hub's start from repointing another hub's sessions at a different lym.
Rewriting a differing script keeps a session started after an upgrade on the script the new binary expects.
Code runs make thousands of git calls in their own temporary repositories, and none writes the code store, so the shim would cost them time for nothing.

Bound: the shim is a convenience, never the boundary.
A session that calls the real git by its full path, clears PATH or starts a process with its own PATH skips it; D8's grants then refuse every write to the code store.
A binary removed while a session it started still runs leaves that session's `git` failing until a revival; a deploy that replaces the binary at the same path keeps the script valid.

### D2 — The real git

The shim runs the real git as the first `git` on PATH outside the shim root.
The resolver skips every PATH entry that lies under the shim root, whichever binary keys it,
so a lym the agent builds or runs with `go run` in the same session skips the session's shim as well.
Inside a tent, every git spawn of `internal/gitexec`, its version probe, config listing and remote URL read included, resolves git the same way, through that one resolver, which the shim shares, and never reaches the shim.
Raw git spawns outside `gitexec`, such as quarry's delta read reached from `internal/planglyph/`, run reads only and pass through the shim.
Outside a tent nothing changes: no lym process outside a tent has the shim directory on PATH.

Rationale: lym's in-tent git calls carry their own `-c` overrides and argv forms the shim would refuse, and they need no broker (D10).

### D3 — Routing by repository

The shim reads git's global options and the subcommand.
A subcommand that is a git builtin outside D4's table passes to the real git with no extra git process.
A subcommand that is not a builtin costs one real-git config read, which expands it through the user's `alias.*` config before the table is read.
For a subcommand in the table, the shim resolves the target repository's common dir with one real-git read from the effective directory, after `-C`.
Only the session's code store is routed: the git common dir of the worktree lym launched the session in, compared by resolved real path.
lym hands the session that common dir in `LYM_CODE_STORE` (new), and that worktree's root in `LYM_WORKTREE` (new),
both set by the confinement environment `internal/shuttleengine/tentaccount.go` builds at each tented start and revival.
Every other repository passes through untouched: `.scratch/` repositories, test repositories under TMPDIR, the records worktree and Bolt, and any other checkout.

Rationale: agents build throwaway repositories and drive other checkouts with `git -C`, and those need nothing from lym.

### D4 — The shim's table

In the code store, the shim forwards three subcommands to the broker and refuses a closed list of other write forms; every other subcommand passes through.

- Forwarded:
  - `add` with pathspecs, `-A`/`--all`, `-u`/`--update`, `-q` and `--`;
  - `commit` with `-m` (repeatable), `-F <file>` or `-F -`, `-a`/`--all`, `-q`, `--allow-empty` and `--no-verify`, and the combined short forms such as `-am`, `-qm` and `-qam`;
  - `reset` with `--soft`, `--mixed` or `--hard`, an optional commit, and `-q`.
- Refused, each with its reason and way forward:
  - `commit --amend`, a commit with neither `-m` nor `-F`, a commit given pathspecs (way forward: `git add` the paths, then commit), `add -f`, `add -p`, `add -i`, `add -e`, `add -N`, and any other flag on a forwarded subcommand;
  - a pathspec carrying git's `:` magic (way forward: name the path plainly, relative to the current directory);
  - a forwarded subcommand given a `-c`, `--git-dir`, `--work-tree` or `--namespace` global option, or run with `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_OBJECT_DIRECTORY` or `GIT_COMMON_DIR` set,
    except an `add` whose `GIT_DIR` names the caller's own worktree admin dir and whose `GIT_INDEX_FILE` names that admin dir's `index`, with the other three unset;
  - a forwarded subcommand whose effective directory, after `-C`, has a toplevel other than `LYM_WORKTREE`, compared by resolved real path, such as another checkout of the code store or a symlink into one,
    naming that checkout as outside the session's worktree; the shim reads the toplevel in the same real-git read as the common dir;
    a hook's `add` under the location variables below is checked by its current directory instead;
  - the write forms of `branch`, `tag`, `stash`, `worktree`, `notes`, `reflog`, `symbolic-ref` and `checkout`/`switch` that create a branch;
  - `update-ref`, `merge`, `rebase`, `cherry-pick`, `revert`, `am`, `fetch`, `pull`, `push`, `gc`, `repack`, `prune`, `pack-refs`, `maintenance`, `replace`, `filter-branch`, `commit-tree`, `write-tree`, `mktree`, `mktag`, `hash-object -w`, and `apply` with `--index` or `--cached`.
- The shim turns the effective directory into the request's pathspecs: it rewrites each pathspec relative to the worktree root, so the request carries no directory.
- The shim reads a `-F` file or stdin itself, inside the tent; the host reads no file the agent names.
- A commit with `-a` is forwarded as two operations in order: a stage in update mode over the whole worktree, then the commit with the hooks run in between,
  so the hooks see the index the commit writes.
- Before forwarding a commit, the shim writes the message to `COMMIT_EDITMSG` in the caller's worktree admin dir,
  and runs the repository's `pre-commit`, `prepare-commit-msg` (given that file and the source `message`) and `commit-msg` (given that file) hooks inside the tent, as git would;
  `--no-verify` skips `pre-commit` and `commit-msg`, and `prepare-commit-msg` runs either way.
  It stops on a hook's failure, and forwards the file's text as the hooks left it.
  Each hook runs with the environment git gives it in a linked worktree: on git 2.53.0, `GIT_DIR=<common>/worktrees/<name>` and `GIT_INDEX_FILE=<common>/worktrees/<name>/index`.
  git commands those hooks run reach the shim in turn, and a hook's `git add` passes the location-variable refusal above as an `add` into the caller's own admin dir and index.
  Under those variables git takes the current directory as the toplevel: on git 2.53.0, from `wt/sub` it answers `wt/sub` with an empty prefix.
  So for such an `add` the shim takes the root from `LYM_WORKTREE`, refuses a current directory outside it, compared by resolved real path,
  and rewrites each pathspec relative to that root from the current directory.
  The host commit writes its tree from the index after the hooks ran, so a hook's re-staged change lands in the commit.
- A `reset` given paths writes only the index in the worktree's own admin dir, so it passes through to the real git with the other worktree-only forms below.

A refusal exits non-zero with a message naming the form, the reason and the way forward:
a commit in place of a stash, `lym fabric merge-in` for a merge in a merge task and lym's run for other merges, fetches and pushes, the host shell for the rest.

Rationale: in the recent transcripts, commits are almost all `-m`, `-F` and `-am`, stages are paths and `-A`, and resets are few and mostly `--hard`.
The entry lists `branch`, `tag` and `update-ref` among the forwarded writes; the table refuses them outright, since no run writes a ref other than its own branch, which `commit` and `reset` already move, and the transcripts show no ref writes by those forms.
Running the gating hooks in the tent keeps a repository's commit checks working while the host runs none.
A root-relative pathspec leaves the host no directory of the caller's to enter, so the host's add starts at the root the identity record names; D7 bounds a swap along a path.

Bound: the refused list is a message aid.
A write form it misses passes to the real git and fails on D8's grants with git's own permission error.
Every form that writes only the worktree, the index and the worktree's own admin dir, such as `rm`, `mv`, `restore`, `checkout -- <path>`, `checkout --detach` and the path form `reset [<commit>] [--] <paths>`, passes through and works as today.
The shell guard's `amend` row refuses `--amend` in the agent's shell; the shim's refusal covers programs the guard does not see.
`post-commit` and the other hooks that cannot stop a commit do not run for a brokered commit.
A `commit -a` whose hook fails leaves its update-mode stage in the index, where git would have left the index as it was.

### D5 — The broker's git request

creel's daemon gains one broker verb for git, beside `start`, `list`, `end` and `relaunch`, carrying one typed operation:

- stage: pathspecs relative to the worktree root, and all or update mode;
- commit: the message text and the allow-empty switch;
- reset: the mode and the target commit id the shim resolved.

The request carries no argv, environment, config, directory or file name.
The daemon runs the operation itself and answers with git's exit status, stdout and stderr, which the shim prints and exits with.
The exchange is bounded by creel's keep-warm cap as every broker exchange is.
The client's failure message for an exchange that passes the cap after the daemon accepted it is chosen per broker verb:
for the git verb it says the operation may have landed and names `git log` and `git status` to check before a retry,
where the strand verbs keep naming `lym shuttle join <id>`.
A daemon that does not answer is met by creel's client retry and its failure naming the dobby and the host shell's creel start;
the shim never falls back to the real git for a forwarded subcommand.

Rationale: a typed request keeps what reaches the host closed, and a git operation is short enough to answer in the exchange.

Bound: the message and the pathspecs are caller text.
lym writes the message into a commit object and hands the pathspecs to `git add` after `--`, run from the worktree root, and neither reaches a pane, a shell or a config key.

### D6 — Placement and rules

The broker places the caller by its kernel credentials and its pane's identity record, as for every broker request, and acts only in the worktree that record names.
The caller's own branch is read from lym's records and the code store's refs, never from HEAD:
for a worktree with a slug, a task or a beam, the pair's branch that `fabricengine`'s pair read finds from the code store's local branches alone,
under the configured `branch_prefix` and any earlier prefix, the slug being the one the broker's worktree facts already hold (`strandbroker.Worktree.Slug`).
That read is new: `fabricengine.Topology.PairTaskBranch` reads the task worktree's HEAD first, so the broker uses a form without that read.
None found, or more than one, refuses.
The prime has no slug, and lym keeps no record of its branch, so the broker refuses every operation in the prime, stages and resets that move no ref included:
the prime's git dir is the common dir itself, so D7's confinement would grant its children write on the whole common dir.
The way forward is the operator working from a host shell.

A reset is ref-moving when its target differs both from the own branch's tip and from the commit HEAD names when the facts are read.
Any other reset, `reset --hard` with no commit included, moves no ref:
the host updates the index and worktree as its mode asks (D7), and while HEAD is detached it writes HEAD to the target, as git moves a detached HEAD.

`Decide` in `internal/strandbroker/decide.go` stays pure over the facts the handler gathers, and refuses:

- a stage whose paths to take include an embedded repository or gitlink: a directory below the worktree root holding a `.git` entry, or an index entry of mode `160000`;
- a commit or a ref-moving reset while HEAD is not a symbolic ref to the own branch, or while a merge, rebase, cherry-pick or revert is in progress in the worktree's admin dir;
  a merge in progress names `lym fabric merge --continue` or `lym fabric merge --abort` as the way forward;
- a ref-moving reset whose target does not contain the branch's floor, or is neither an ancestor of the branch's tip nor in the branch's trusted reflog;
  the floor is the tip of the branch's origin tracking ref, or its merge base with its parent branch when no tracking ref exists, and a reset with no floor found refuses;
  D7 reads the floor again before the swap, origin's tip for the branch included;
- a reset that moves no ref while HEAD is a symbolic ref whose commit is not the target, since git would move that branch;
  the way forward is `git switch` to the own branch or `git checkout --detach` first;
- a `--soft` reset while a merge is in progress or the index holds an unmerged entry;
  the way forward is `lym fabric merge --continue` or `lym fabric merge --abort`, or a `--mixed` or `--hard` reset, which clears the merge state (D7);
- a pathspec that git resolves outside the worktree;
- any operation in the prime.

Stages and resets that move no ref are exempt from the HEAD, in-progress and floor rules, but for the symbolic-HEAD rule above on a reset that moves no ref and the `--soft` rule.
Each refusal names its rule and the way forward.

Rationale: the entry asks lym to refuse another branch's refs, a deletion and a rewrite of pushed history;
a run's agent writes only its own branch forward, and may rewind or redo only its own unpushed commits.
An embedded repository's own config can name a filter, and on git 2.53.0 the probes disagree on whether an outer command runs it.
One saw the clean filter of a tracked gitlink's repository run on an outer `add -u`, `commit -a` and `status`.
Two others saw none run: for an untracked embedded repository under `add -A`, which staged it as a `160000` gitlink, or under `add -- <dir>`, and for `add -u` over a tracked gitlink.
`internal/gitexec/doc.go` states a nested repository's filter driver still runs.
The record takes the case where it runs, so the host never stages a path that reaches one, and the host-execution criterion pins each stage form the host runs:
`add` with paths, `-A`, `-u`, and `commit -a`'s update-mode stage, over an untracked embedded repository and over a tracked gitlink.
A reset that moves no ref writes only what the tent may already write, so it needs no ref rule, and `reset --hard` to discard worktree changes works on a detached HEAD.

Bound: the floor and the reflog are trustworthy only while the tent cannot write `refs` and `logs`, so D6's reset rule holds once D8 is in force, and the two land together.
The trusted reflog holds only the entries the host wrote, those whose message carries the broker's mark, which D7 writes on each ref move;
reflog lines a tent wrote before D8 landed survive the landing and are not read.
A tent that forged the mark before the landing is a residual of the landing window.
An operator's `lym claude run` or `lym claude login` session has no pane identity record; the broker refuses it, naming the host shell, so such a session commits from a host shell.

### D7 — Host execution

The broker's handler runs each operation through general verbs of `internal/fabricengine` that act on a pair's own branch, named with its old tip, and know nothing of creel.
They run git through `internal/gitrepo` methods over `internal/gitexec`, adding a method where the operation has none;
the destructive ones, the index and worktree resets and the removal of merge state, live in `internal/fabricengine/destroy.go`.
No host git command follows the worktree's HEAD or reads its in-progress state:

- a commit writes a tree from the worktree's index, makes a commit whose sole parent is the own branch's tip the facts read, and moves the own branch's ref by compare-and-swap from that tip;
- a ref-moving reset moves the own branch's ref by compare-and-swap from the tip the facts read;
  `--soft` stops there, `--mixed` then resets the index from the target tree, and `--hard` the index and the worktree;
- a reset that moves no ref resets nothing for `--soft`, the index for `--mixed`, and the index and the worktree for `--hard`, from the target tree,
  and, while HEAD is detached, writes HEAD to the target (D6);
- a `--mixed` or `--hard` reset of either kind also removes the merge state git's reset removes from the worktree's admin dir:
  `MERGE_HEAD`, `MERGE_MSG`, `MERGE_MODE`, `MERGE_RR`, `AUTO_MERGE`, `SQUASH_MSG`, `CHERRY_PICK_HEAD` and `REVERT_HEAD`,
  so a later `lym fabric merge --continue` finds no merge to conclude;
- a stage runs `git add` from the worktree root with the request's pathspecs after `--`, against a private copy of the worktree's index:
  the host takes the worktree's `index.lock` by creating it exclusively, opens `index` without following a symlink, refuses anything but a regular file,
  and copies it into a private directory made for the stage under the host-private directory below, which holds the copy and the lock git takes beside it;
  it refuses when the copy holds a gitlink under the stage's pathspecs;
  it runs the add against the copy, refuses and drops the copy when it then holds a gitlink under those pathspecs,
  and otherwise writes the copy into `index.lock` through the descriptor it created and renames it over the index, releasing the lock on every path.

The host-private directory is `lym-host` (new, named in `internal/lymdirs`), under lym's per-user state directory, which the start check already refuses a tent able to write (`tentGuards` probes that directory).
The shipped policy grants that directory `[read]` (`grants.yaml`, `lym-state`), so a tent can read a stage's index copy there:
a copy of the index the session already writes, since the host opens `index` without following a symlink and takes a regular file only.
The per-stage directories sit there rather than under `lymtemp`, whose run dirs lie under the tent-writable `lym_temp` grant;
`PATTERN-lym-files` gains that exception (`## PATTERN changes`).
They lie in one directory per hub under `lym-host`, named by the hub's anchor hash as `tenter-git`'s are;
the host removes a stage's directory on every path it returns by, and the daemon removes every stage directory left in its hub's directory at its start, before it serves a request.
Every tent-writable path the daemon or a gated run (D10) reads or writes outside the confinement,
such as the admin dir's `index`, `HEAD` and merge state files, `fabric-merge.json` and webster's files under the worktree's `_lym/webster`,
is opened from its directory, which the host opens by the path it resolved itself, without following a symlink below that directory;
anything but a regular file refuses, and a file the host writes there is written beside its target and renamed into place.

Immediately before a ref-moving reset's swap, the host tries, without waiting, the code store's push round lock and then its remote-refs lock (`gitrepo`'s `HoldRemoteRefs`).
`gitrepo` keeps the round lock inside its push round (`internal/gitrepo/pushround.go`), so a new `gitrepo` method takes it for a caller other than a push.
A held lock refuses the reset with nothing changed, naming a retry as the way forward.
Once both are taken, no push lym makes through `gitrepo` transfers, and the host reads the floor again: D6's floor and origin's tip for the branch, read with `ListRemote`.
It refuses with nothing changed when the target does not contain both.
When origin holds no branch of that name, or the hub's push skip is set, D6's floor alone counts;
a failed read of origin refuses, naming a retry and, while origin stays unreachable, the operator's reset from a host shell.
Each ref move writes its reflog entry with the broker's mark in its message.
A ref that moved since the facts were read fails the swap, and the operation answers non-zero with nothing changed.
Every host git child takes lym's hooks directory and has the program-running keys overridden, as for every git lym runs.
Each ref move and each commit object is made outside the confinement, by plumbing that touches no worktree path:
`commit-tree` with its parents named, and `update-ref` with the own branch's full ref name, the new value and the old one.
Every unconfined ref update, the gated kinds' included, runs with the common dir as git dir (`--git-dir=<common dir>`),
so HEAD is the main worktree's and git writes no reflog in the caller's admin dir, where it would follow a symlink the tent planted.
The detached-HEAD write of D6 is a host file write under the no-follow rule above, never a git ref update.
Every host git child that reads or writes the worktree or its index, such as `write-tree`, `add`, `read-tree` and `update-index`,
runs under a tenter confinement from a second shipped policy, `internal/tenting/hostgitpolicy/grants.yaml` (new).
Its placeholders are `worktree`, `git_dir`, `git_common_dir` and `stage_dir` (new), which a new constructor beside `tenting.ForAgent` fills;
`stage_dir` names the stage's private directory, and for any other operation an empty private directory made for it the same way.
It grants `[read, write]` on the worktree root, its own admin dir, the code store's `objects` and `stage_dir`, `[read]` on the rest of the common dir, and the read grants git needs to start;
it grants no write on the code store's `refs` or `logs`, which no confined child writes, since the broker refuses every operation in the prime, whose admin dir is the common dir (D6).
Its `read_only` section pins what the agent policy pins of the admin dir and the worktree:
`${git_dir}/commondir` (`missing: skip`), `${worktree}/.git` (`type: file`) and `${git_dir}/config.worktree` (`missing: forbid`),
so no child redirects the common dir that later unconfined git reads.
Its `env` section keeps `PATH`, `HOME`, `USER`, `LOGNAME`, `LANG`, `LC_*`, `TZ` and `XDG_CONFIG_HOME`, so git finds the operator's config and identity,
and `GIT_INDEX_FILE` and `GIT_OPTIONAL_LOCKS`, which lym hands a child; it sets none.
Its `network` section is `access: none` with `local_tcp: deny`: no confined child reaches a remote, since pushes and reads of origin run outside it and touch no worktree.
tenter refuses a grants file without its `env` and `network` sections (tenter README, Grants file and Refusals, at the version `go.mod` requires).
One policy serves every operation, so a reset's children may write the code store's objects as a stage's do.
Its config directory is one directory per hub under `tenter-git` (new, named in `internal/lymdirs`) in lym's per-user state directory, named by the hub's anchor hash as reed's per-anchor directories are.
The tent reads that directory and writes neither it nor its parent, so no tented session can delete it or put a link to another approved directory in its place, which tenter would follow (tenter README, Config directory).
The operator copies the shipped policy there and approves it from a host shell with `lym tenter approve` under `TENTER_CONFIG_DIR` naming it, as D8's policy is approved.
tenter refuses a start under a config directory not approved, so while the policy is missing or unapproved the broker refuses each operation with nothing changed,
naming the way forward: copy the shipped policy into that directory and approve it (`tenting.Confinement.ApproveLine`) from a host shell.
The commit's identity is the operator's git config, which the tented session's own commits read today.
The agent's environment is not carried, and no hook of the repository runs on the host.
The daemon logs one line per operation served, naming the caller, the operation and the outcome.

Rationale: the worktree's admin dir stays writable to the tent (D8), so HEAD, `MERGE_HEAD` and the like can change between the check and the run; naming the ref and its old value closes that gap.
The tent writes the index too, so the host checks and writes a copy it alone holds, in a directory the tent cannot write; a gitlink planted after the check never reaches the add.
The tent can replace any file it writes with a symlink, so the unconfined host follows none, and copies no file it did not choose to where the tent reads it.
git opens a reflog for appending without refusing a symlink, so an unconfined ref update with the caller's admin dir as git dir would append to any file the tent pointed `logs/HEAD` at,
the code store's `config` or `packed-refs` included; that is read from git's files ref backend, not run, and the host-execution criterion pins it.
Landlock refuses a write under a `[read]` grant, so the ref moves run outside the confinement, where they touch no worktree path the tent could swap.
The background pusher can advance the floor between the facts and the swap.
A push transfers outside the remote-refs lock and writes the tracking ref under it only afterwards (`internal/gitrepo/doc.go`), so the tracking ref can lag origin:
holding the round lock stops a transfer, and reading origin's tip covers a push that landed before the lock was taken and has not yet written its tracking ref.
A push made outside `gitrepo`, such as an operator's `git push` from a host shell, is not held back; the read of origin's tip catches one that landed before it.
tenter's freeze is no guard here: it holds a start only under a policy with a `git_check` section, which the shipped policy lacks.

Bound: the tent writes the worktree while the host's add and checkout run in it, and can swap a directory for a symlink between git's leading-path check and its use.
The confinement holds such a swap to paths the tent can already read, and to writes inside the worktree and its admin dir:
a stage can read a file of the common dir into a blob, and nothing outside the worktree, its admin dir, the common dir and the stage's private directory is read or written.
On a host without tenter's `namespaces` layer nothing under `read_only` is mounted (tenter README, Read-only paths),
so there a child can write the admin dir's `commondir` and `config.worktree` and the worktree's `.git`.
The worktree's `logs/HEAD` gets no entry for a brokered commit or ref-moving reset, so `git reflog` and `HEAD@{n}` there miss them;
`<branch>@{n}` and `git reflog <branch>` read the branch's reflog in the common dir, which holds each.
Any program a host git child runs inherits the confinement, its write on the code store's objects included:
a filter an embedded repository's config names could write or delete objects there, so D6's refusal and the checks of the index copy are what keep a stage from reaching one.
Such a program moves no ref, and under tenter's `namespaces` layer reaches no network;
without that layer it makes no TCP connection, while UDP stays open (tenter README, Requirements).
A code store that tracks a submodule refuses a tented stage whose pathspecs reach it, `-A`, `-u` and `commit -a` over the whole tree included;
the way forward is to stage the other paths by name.

### Added after Discussion (parent, 2026-12-13): The git request's caller text is stated in PATTERN-strand-broker

Decision: Record a PATTERN change to PATTERN-strand-broker naming the git request's commit message and pathspecs as the caller text it carries, checked against facts read on the host.

Rationale: The record's Constraints already say the entry's change states this caller text, and D5's Bound names it; the PATTERN changes section omitted the line, which would leave PATTERN.md false once the git verb lands.

### Added after Discussion (parent, 2026-12-13): The shim grant comes through tenter's lym-agent test data

Decision: Option (a): the mirror test stays an exact equality. ly:orch has asked ten:orch (creel #7880) to add git_shim_dir granted [read, exec] to tenter's cli/testdata/lym-agent/grants.yaml and tag a release; a card of this run bumps go.mod to that tag and adds the same grant to internal/tenting/agentpolicy/grants.yaml. The tag will be recorded here when it exists; plan the bump with the version left to that card.

Rationale: The narrower reading: the equality is what lets tenter's escape tests prove lym's policy, and the design already routes D8's policy changes through tenter's test data. A lym-only exception list would loosen that proof for every later change.

### Added after Discussion (parent, 2026-12-13): The tenter tag for the shim grant is v0.5.0

Decision: tenter v0.5.0 (commit 3eff60d) adds placeholder git_shim_dir and grant git-shim-dir with access [read, exec] to cli/testdata/lym-agent/grants.yaml; git-objects, git-refs and git-logs are unchanged. The card that bumps go.mod uses v0.5.0.

Rationale: Names the tag the earlier decision 'The shim grant comes through tenter's lym-agent test data' left open.

### Added after Discussion (ahead-align, 2026-12-14): Card 4 builds the reflog mark into hostRunReason

Decision: Card 4 (4 — fabricengine-host-git-request) edits the constant `hostRunReason` in `internal/fabricengine/hostgit.go`, not `moveOwnRef`: `HostReflogMark` holds `lym host run`, and `hostRunReason` becomes `HostReflogMark + ": "`, so the text the trusted reflog keeps and the text every host ref move writes come from one constant. The card's Edit list swaps `internal/fabricengine#moveOwnRef` for `internal/fabricengine#hostRunReason`, and `moveOwnRef` stays as it landed. The trusted reflog then also lists the own branch's moves made by the host merge-in and by webster's host reset, which D6 counts, since the host wrote them. The ImpactSummary says `hostRunReason` keeps its text through the constant. Cards: fabricengine-host-git-request.

Rationale: tent-git-host-runs (8b174ba) put the literal in `const hostRunReason = "lym host run: "` in `internal/fabricengine/hostgit.go`. `moveOwnRef` takes its reason as a parameter, and its callers in `hostgit.go` and `hostmerge.go` pass `hostRunReason` plus the operation's name, so `moveOwnRef` holds no literal for the card to replace.

### Added after Discussion (ahead-align, 2026-12-14): Card 4 reads the own branch through NewTopology

Decision: Card 4 (4 — fabricengine-host-git-request) has `ReadHostGitFacts` read `OwnName` and `OwnTip` the way the landed host entries do: `LoadConfig(ConfigDirs(l))`, then `NewTopology(cfg).PairOwnBranch(l, l.WorktreeName)`, with no HEAD read and no `Open` of the pair. Its Uses swaps `internal/fabricengine#Open` for `internal/fabricengine#LoadConfig`, `internal/fabricengine#ConfigDirs` and `internal/fabricengine#NewTopology`. Cards: fabricengine-host-git-request.

Rationale: tent-git-host-runs (8b174ba) reads the own branch in `onHostFabric` (`hostmerge.go`) and `HostHeadOnOwn` (`hostreset.go`) from a `Topology` built from the loaded config. The `*Fabric` that `Open` returns holds no topology, so the card's "`Open` the pair at l, then `PairOwnBranch`" reaches no `PairOwnBranch`. The snapshot's card 8 said each host merge entry opens the pair with `Open` and then reads the own branch.

## Constraints

- `PATTERN-strand-broker`: the broker places the caller by credentials and identity record, never by a name it sends; D5's git request and D10's `fabric-merge` kind carry caller text, which the entry's change in `## PATTERN changes` states.
- `PATTERN-gitrepo-client-boundary`: the host runs git only through `gitexec` and `gitrepo`; lym never runs `git add -f`, which is why D4 refuses `add -f`.
  The shim is lym code that passes the agent's own git through and runs the commit hooks inside the tent, an exception the entry's change in `## PATTERN changes` states.
- `PATTERN-tent-exits`: the github route allows no `git-receive-pack`, so a push from a tent fails today; D4's refusal of `push` changes no exit.
  D10's `webster-reset` has the host push the caller's own branch on a tent's request, the one push a tent requests and the one that can rewind origin's branch, which the entry's change in `## PATTERN changes` states.
- `PATTERN-lym-files`: `lym-host` lies under lym's per-user state directory, and D7's per-stage directories there are an exception to temp via `lymtemp`, which the entry's change in `## PATTERN changes` states.
- `PATTERN-refusal-way-forward`: every shim, broker and `lym fabric` refusal names its way forward.
- `PATTERN-fabric-boundary`: running git on the code store stays in `internal/fabricengine`, in-process:
  the broker's handler and the gated runs call its general verbs on a pair's own branch, with the destructive primitives in `destroy.go`;
  the daemon touches no records store, and fabric gains no knowledge of creel.
- tenter at the pinned version (`v0.3.1-0.20261213122609-6fcfd55c1e04`): a grant's access is a Landlock allow-list of `read`, `write`, `exec`, `ioctl` and `connect`, so dropping a grant takes its writes away; `read_only` mounts need the namespaces layer, so D8 drops grants rather than mounting, and the host-git policy's pins (D7) hold only on a host with that layer.
- git 2.53.0 on the host: a linked worktree keeps HEAD, the index and its own reflog in its admin dir under `<common>/worktrees/<name>`, and writes the common dir's `objects`, `refs` and `logs` on a commit, a stage of new content and a ref-moving reset (the shipped policy's comment on its git grants states the same).

## Auto-mode assumptions

- Code runs get the grants without the shim (D1).
- `stash` is refused in the code store, since `refs/stash` is shared by every worktree of the store (D4).
- `fetch` and `pull` are refused in the code store (D4).
- The shim runs the gating commit hooks inside the tent (D4).
- `commit -a` is a brokered stage, then the hooks, then the commit (D4).
- The prime refuses every brokered operation, having no recorded branch and the common dir as its git dir (D6).
- The host's worktree-touching git runs under a tenter confinement (D7).
- Merge-task steps and Master's report-head reset run on the host as new gated kinds (D10).
- A tented `lym fabric add`, from the orch or a darn writer's bench, refuses rather than reaching the host (D10).
- A tented `MergeTree` writes into a private object directory rather than reaching the host (D10).
- One host-git policy serves every brokered operation, a reset's write on the code store's objects included (D7).
- Ref moves and commits run by plumbing outside the host-git confinement, which confines only index and worktree writes (D7, D10).
- The host-git policy's config directory sits in lym's per-user state directory, and the stage's index copy in the host-private directory `lym-host` under it, which the tent reads and does not write (D7).
- The start check refuses an old approved policy rather than warning (D9).
- The records store goes to a note (D11).

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - hookspath-devnull-fails-commit (class design, severity MEDIUM, open in rounds 1)
  - instructions-name-refused-git-forms (class scope, severity MEDIUM, open in rounds 1)
  - refused-commit-a-leaves-stage (class design, severity MEDIUM, open in rounds 1)
  - tented-session-path-replaced-not-prefixed (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier-0 broad table test of `Decide` covers the git request: a commit on the caller's own branch allowed; refusals for a detached HEAD, another branch, an operation in progress, a stage reaching an embedded repository or a gitlink, a pathspec outside the worktree, a reset below the floor, a reset to a commit outside the branch's history and trusted reflog, a reset with no floor, a reset that moves no ref while HEAD is a symbolic ref to another commit, a `--soft` reset during a merge, and a commit, a stage and a `reset --hard` with no commit in the prime; a stage, a `reset --hard` with no commit and a `reset --hard` to the detached HEAD's own commit allowed on a detached HEAD; a `reset --soft` to an own unpushed ancestor allowed as ref-moving (D5, D6).
- A tier-0 broad table test of the shim's reading covers argv to pass, forward or refuse: each forwarded form of D4 with its typed operations, `commit -a` as a stage then a commit, a pathspec given from a subdirectory rewritten relative to the root, `-C` routing, an effective directory through a symlink into another checkout refused, an alias, a repository other than the code store passing through, the path form of `reset` passing through, a refused write form, `--amend`, a commit with pathspecs, `-c`, `--git-dir` and a location variable on a forwarded subcommand, and an `add` with `GIT_DIR` and `GIT_INDEX_FILE` naming the caller's own admin dir and index forwarded, from a subdirectory with its pathspec rewritten relative to `LYM_WORKTREE` (D3, D4).
- A host-execution test of the commit, reset and stage operations on a real repository, the tier the `gitrepo` tests of commits run in: with the worktree's HEAD rewritten to another branch between the facts and the run, the operation moves no ref but the own branch, or fails the swap and changes nothing; a commit with a planted `MERGE_HEAD` makes a one-parent commit; a gitlink written into the worktree's index after the facts makes the stage refuse with the index unchanged; an origin tracking ref advanced past the target between the facts and the swap makes the reset refuse with nothing changed, and so do a held remote-refs lock, a held push round lock, and a push that has sent the branch to origin but not yet written the tracking ref;
  a `reset --soft` moves the ref and leaves the index and the worktree unchanged;
  for each stage form the host runs (`add` with paths, `-A`, `-u`, and `commit -a`'s update-mode stage), over an untracked embedded repository and over a tracked gitlink whose own config defines a clean filter that writes a marker file, the stage refuses and the marker is absent;
  with `index` replaced by a symlink to a marker file, the stage refuses and no copy of the marker exists;
  with the admin dir's `logs/HEAD` replaced by a symlink to a marker file, a brokered commit lands and the marker is unchanged;
  after a conflicted merge, a brokered `reset --hard` leaves no `MERGE_HEAD`, and a following `lym fabric merge --continue` makes no commit (D6, D7).
- A tier-2 end-to-end test on a real reed server and creel daemon: a tented strand's `git add` and `git commit -m` in its worktree land one commit on its branch through the broker, with the daemon's log line naming the operation; its `git branch -D` and `git update-ref` in the code store are refused by the shim; a `git commit` in a repository under its `.scratch/` passes through; a failing `pre-commit` hook stops its commit; a `pre-commit` hook that runs `git add` lands its staged change in the commit; a `commit-msg` hook that rewrites the message lands the rewritten text (D1, D3, D4, D5, D7).
- Inside a tent, `internal/gitexec`'s spawns resolve a git outside the shim root, held by a `gitexec` test of the shared resolver with a shim directory first on PATH, and with a second binary's shim directory under the same root first on PATH (D2).
- Figure: the added latency of the shim, each the median of 20 runs against the real git, stated in `lym gitshim`'s package doc (D1, D5):
  on a pass-through `git rev-parse HEAD` in a task worktree with no tent, with the shim directory first on PATH and `command -v git` in the measuring shell naming the shim's script;
  and on a brokered `git commit -m` of one changed file from the tier-2 end-to-end harness's tented strand, with the daemon's log lines for the runs matching the run count.
- Review: `internal/gitexec/doc.go` states that git inside a tent is the real git outside the shim root, and `pattern/PATTERN-gitrepo-client-boundary.md` says the same where it says a process inside a tent runs git itself,
  and states the shim's exception: it passes the agent's own git through and runs the commit hooks inside the tent (D2, D4).

## PATTERN changes

- `PATTERN-gitrepo-client-boundary` — changes: Running git or writing remote-tracking refs: via gitexec/gitrepo, raw if pinned; lym hooks only, no repo programs (tent shim: agent git, hooks in-tent), freeze while a `git_check` start runs; fabric parses no git output, gitrepo/dotgit do; fetch/pull/push under remote-refs lock. (test)
- `PATTERN-strand-broker` — changes: No request carries a key, a command line, an argv or an environment, or caller text bar what its kind states: fabric-merge's step and merge-stage's paths, and the git request's commit message and pathspecs, checked against facts read on the host. None starts an orchestrator. (test) — added after Discussion (parent, 2026-12-13)
