# Support log — tent-git-writes-via-broker

## Interview

### Turn 1 — exploration (autonomous, no advisors)

The session ran autonomously; every pick below is an auto-pick in the question ledger.
The board holds no `Decision for tent-git-writes-via-broker:` note.
Related entries read: the project `closed-area`, the notes `git-under-tent-f-followup-1aebb4`, `autorun-files-read-only-policy` and `area-trial-lyt`; `lym loom peers` shows no peer touching the broker, the shim or the policy.

Facts found:

- The shipped policy grants `[read, write]` on the code store's `objects`, `refs` and `logs`, on the worktree's admin dir and on Bolt's common dir's three; the common dirs' roots are `[read]`.
- The policy must match tenter's lym-agent test data at the pinned tenter version, so a grant change needs tenter's repository first (as the autorun note found).
- `gitexec` spawns `git` from PATH with no pinned path, so a shim on PATH would catch lym's own in-tent git unless it resolves around it.
- The strand broker's requests are a closed set placed by credentials and identity record; its pattern bars caller text, which a commit message is.
- Agents commit their own code by stencil instruction ("commit with normal git"); lym commits records and has no verb that commits code for an agent.
- In-tent lym verbs that write the code store: only `lym fabric` write verbs; gate, card verify, farm, loom decision, board and creel write none; the review tree snapshot and format step run in host-run drivers; batten's arm refuses in a tent.
- Recent transcripts (3000 of the last 14 days' loomyard transcripts, about 24k git calls): reads dominate (log 6405, diff 4442, status 2915, show 1845); writes are `commit` 2859 (about 2300 `-m`, 227 `-F`, 165 `-am`, 42 `--allow-empty`), `add` 2454 (about 2150 paths, 278 `-A`, 9 `-u`), `fetch` 123 (mostly `-C` into other repositories), `checkout` 58 (about 70 `--detach <sha>` across forms), `rm` 41, `reset` 13, `mv` 12, `stash` 10, `merge` 3; no rebase, cherry-pick, revert, update-ref or full-path git.
- tenter's `read_only` mounts can narrow a write grant but need the namespaces layer; dropping the grant does it with Landlock alone.

### Turn 2 — design picks

Each question with its recommendation and the alternatives weighed; all auto-picked as recommended.

1. Request shape: typed operations (recommended) versus forwarding git's argv to the host. Typed keeps the host from reading agent-named files (`commit -F ~/.ssh/...`) and running option-borne programs.
2. Which subcommands forward: `add`, `commit`, `reset` (recommended), the forms that need the common dir; `rm`, `mv`, `checkout --detach` and `restore` write only the worktree's own admin dir and pass through.
3. Stash: refuse (recommended) versus broker; `refs/stash` is shared by every worktree.
4. Fetch and pull: refuse (recommended); lym's pusher and fabric keep origin current, and the 118 fetches seen target other repositories.
5. Reset bound: target must contain the floor (recommended) versus ancestors only, which would block redoing a reset.
6. Shim for code runs: none (recommended); tests make many git calls in their own repositories.
7. Shim location: a state dir with a new read-and-exec grant (recommended) versus the session's TMPDIR, which needs no grant but which the session can empty.
8. Execution: synchronous in creel's daemon (recommended) versus a detached host runner and join.
9. Old approved policies: refuse the start (recommended) versus a warning; tenting runs only on the trial hub.
10. Records store: a follow-up note (recommended) versus closing it here, which would route lym's own board and records verbs.

### Turn 3 — lens review

All six forks returned a report; none returned nothing.
Duplicates merged across lenses are listed once, with every lens that raised them.

- interactions, walkthrough, bound-breaker — BLOCKING: HEAD in the writable admin dir can be flipped between the check and the host's porcelain commit or reset, moving another branch. Fixed: D6 reads the own branch from lym's records, D7 commits with an explicit parent and moves the named ref by compare-and-swap, never following HEAD; new host-execution criterion.
- bound-breaker — BLOCKING: the host's `git add` runs a filter an embedded repository's config names, and the freeze is no guard under the shipped policy, which has no `git_check`. Fixed: D6 refuses a stage reaching an embedded repository or gitlink; D7 drops the freeze claim and says why.
- existing-paths — BLOCKING: `lym claude run` and `login` sessions get the dropped grants but no shim and no identity record. Fixed: named out of scope with the loss stated as D6's bound and in Scope; plan note names `internal/claudecli/machine.go`.
- interactions, existing-paths, walkthrough, bound-breaker — MEDIUM: one per-user shim script repointed by every hub's start and written non-atomically. Fixed: D1 keys the directory by lym binary path and writes by rename; bound for a removed binary.
- bound-breaker — MEDIUM: a reset to another task's tip passes "contains the floor". Fixed: D6 also requires the target be an ancestor of the tip or in the branch's reflog.
- board-scope — MEDIUM: brokered commits skip the repository's commit hooks the entry expects to work. Fixed: D4 runs `pre-commit` and `commit-msg` inside the tent before forwarding; non-gating hooks stated as a bound.
- board-scope — LOW: D4 narrows the entry's forwarded list. Fixed: D4's rationale states why `branch`, `tag` and `update-ref` are refused.
- board-scope — LOW (decision): D9's refusal against the `lyt` trial and a joint tenter request with the autorun note. Fixed: added to Open risks for the parent.
- interactions, walkthrough — LOW: HEAD and floor rules over-refuse stages and path-form resets. Fixed: D6 scopes them to commits and ref-moving resets.
- interactions — LOW: `-C` into another checkout of the store gets a misleading message. Fixed: D4 names it.
- interactions — LOW: the floor is forgeable until D8 lands. Fixed: D6's bound ties the two to land together.
- interactions — LOW: D2's criterion held by the wrong test. Fixed: names a `gitexec` test of the shared resolver.
- interactions — LOW: no floor defined. Fixed: D6 refuses a reset with no floor.
- existing-paths — LOW: D2's claim too broad. Fixed: D2 names gitexec's separate spawns and the raw read spawns that pass through.
- walkthrough — LOW: `git commit <pathspec>` unstated. Fixed: refused in D4 with the add-then-commit way forward.
- walkthrough — LOW: a timeout after accept hides a landed commit. Fixed: D5's failure message names checking `git log` and `git status`.
- walkthrough, bound-breaker — LOW: "no extra process" inexact. Fixed: D3 says no extra git process.
- bound-breaker — LOW: aliases and unknown global options misread. Fixed: D3 expands aliases; unknown options fall to D4's bound.
- bound-breaker — LOW: common-dir string compare misses symlinked paths. Fixed: D3 compares resolved real paths.
- leanness — LOW: D4's pointer to the support log. Fixed: the transcript facts inlined.
- leanness — LOW: Constraints restating D1 and D7. Fixed: the cli-cobra, lym-files and engine-parity bullets cut; the gitrepo bullet keeps only `add -f`.
- leanness — LOW: D10's checked-verb list. Fixed: compressed to one clause.
- leanness — LOW: D5's rationale argues a rejected alternative. Fixed: clause cut.
- leanness — LOW: Auto-mode bullets repeat decisions. Rejected: each bullet is one short line naming the assumption and its decision, which the section exists to list.
- leanness — LOW: the shell-guard plan note repeats D4. Fixed: folded into D4's bound, note cut.
- leanness — LOW: figure measured on `lyt`, which the run cannot reach. Fixed: measured in a tented task worktree of the run's own hub.

## Rejected alternatives

- Forwarding git's argv to the host: the host would read any file a `-F`, `--template` or pathspec names and honour option-borne programs; the broker's pattern bars a command line.
- A reference-transaction hook enforcing ref rules on argv-forwarded git: it guards refs but not the host-side file reads, and it would run for every lym git call.
- Keeping `objects` writable and dropping only `refs` and `logs`: the entry's fault includes deleting the object store.
- A `read_only` mount on the code store's three directories: needs the namespaces layer, while dropping the grant needs Landlock alone.
- The shim in the session's TMPDIR: no grant change, but the session can delete or replace it, and the grant change is needed anyway.
- An `argv[0]` dispatch of the lym binary linked as `git`: it bypasses the one cobra root.
- Brokering `stash`: shared `refs/stash` lets one session pop or drop another's entry.
- Brokering `fetch`: no run needs it in the code store, and it adds a host network call on agent request.
- The shim for gate tiers: per-call cost on tests' own repositories with nothing gained.
- One shim script per user holding the last starter's lym: hubs on one machine run different builds, so each start would repoint the others' sessions.
- Host porcelain `git commit` and `git reset` following HEAD: the tent can rewrite HEAD between the check and the run.
- Relying on tenter's freeze for host-side filters: the shipped policy has no `git_check`, so no freeze runs.
- Giving `lym claude run` sessions a broker placement: they have no pane identity record, and a new placement path for operator sessions is a design of its own.
- Skipping repository commit hooks for brokered commits: silently drops a hub's commit checks.
- Closing the records store here: in-tent lym writes it daily, so it needs its own routing design.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 request shape — auto-pick: typed operations. Resolved.
- Q2 forwarded subcommands — auto-pick: `add`, `commit`, `reset`. Resolved.
- Q3 stash — auto-pick: refuse in the code store. Resolved.
- Q4 fetch and pull — auto-pick: refuse in the code store. Resolved.
- Q5 reset bound — auto-pick: target contains the floor. Resolved.
- Q6 shim for code runs — auto-pick: none. Resolved.
- Q7 shim location — auto-pick: state dir with a read-and-exec grant. Resolved.
- Q8 execution — auto-pick: synchronous in the daemon. Resolved.
- Q9 old approved policies — auto-pick: refuse the start. Resolved.
- Q10 records store — auto-pick: follow-up note in `closed-area`. Resolved.
- Q11 tenter test data change — open, for the parent: the grant change needs tenter's repository at a pinnable version (Open risks).
- Q12 commit hooks — auto-pick after the lens review: the shim runs `pre-commit` and `commit-msg` inside the tent. Resolved.
- Q13 `lym claude run` sessions — auto-pick after the lens review: out of scope, the loss stated. Resolved.
- Q14 landing timing against the `lyt` trial — open, for the parent (Open risks).
