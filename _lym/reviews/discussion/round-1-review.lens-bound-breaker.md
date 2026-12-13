```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I tried to break every bound, guarantee and claim about existing code that the record states.

**Claims attacked**
- D1, real git by full path or a cleared PATH fails on D8: held.
- D1, an existing script is left unchanged and stays valid across deploys: broken, LOW (finding 9).
- D2, gitexec spawns inside a tent never reach the shim: broken (finding 6).
- D2, raw spawns outside gitexec only read: held. The only ones are `gitkit` and `hubforge` (test kits) and quarry's read.
- D3, no extra git process outside the table: broken for aliases, LOW (finding 8).
- D3, only the code store is routed, by `-C`: partly broken. `--git-dir` and `--work-tree` are not refused (finding 8).
- D4, git commands that hooks run reach the shim and work: broken (finding 3).
- D4, forms writing only the worktree, index and admin dir work as today: held. The parent's probe pins `rm --cached`, `restore --staged`, `checkout -- path`, `reset -- path`, `checkout --detach` and `checkout <branch>`.
- D4, a missed write form fails on D8: held.
- D5, caller text is only the message and pathspecs and reaches no shell or config: broken. The stage directory is caller text too, and it acts on the host filesystem (finding 1).
- D5, a timeout after accept names `git log` and `git status`: unsupported by today's client (finding 10).
- D5, no fallback and no duplicate on retry: held. `brokercall.go:57-64` does not retry once the request was written.
- D6, acts only in the worktree the identity record names: broken (finding 1).
- D6, embedded-repo or gitlink refusal: racy, premise unpinned, and `commit -a` is not covered (finding 4).
- D6, floor and reflog trustworthy once D8 lands: weakened by reflog lines written before D8, LOW (finding 9).
- D7, the host follows no HEAD and no in-progress state, via CAS: held for refs. Its host filesystem operations on a tree the tent writes have no stated bound (finding 5).
- D9, the probe catches an old approved policy: held for whole-directory grants. I did not judge grants on subdirectories.
- D10, no in-tent lym verb writes the code store: broken twice (findings 2 and 7).
- Constraint on `PATTERN-tent-exits`: held.

**Findings**

1. **BLOCKING · design · D5/D6** (`decision-record.md:104`, `:126`). A stage's directory that is a symlink into another worktree makes the host `git add` stage into that other worktree's index.
   - Counterexample, pinned on git 2.53.0 in `.scratch/gitcheck-bound-breaker`: in wt1, `ln -s ../wt2 lnk`, then `git -C wt1/lnk add -- new` exited 0.
   - `git -C wt2 diff --cached` then listed `new`, and wt1's index was unchanged.
   - D6 refuses only "a directory outside the caller's worktree" and does not say the check uses the resolved path.
   - The tent can also swap a real directory for a symlink between the handler's facts and the host's `chdir`.
   - D5's bound counts only the message and pathspecs as caller text.
   - Fix: resolve the directory on the host after the check, or run `git add` from the root with pathspecs only, and state the bound.

2. **BLOCKING · design · D10** (`decision-record.md:183-184`). The claim that the in-tent verbs agents run write nothing there is false for merge tasks.
   - `internal/fabriccli/doc.go` (Merge section) says a merge task's darn writer runs `merge-in`, `merge-stage`, `merge --continue` and `merge --abort` in its own worktree.
   - `internal/beamcli/mergeparent.go:154-155` tells the writer to run them.
   - D10 makes exactly these verbs refuse inside a tent.
   - D6 refuses a commit during a merge, and D7 makes a one-parent commit even with `MERGE_HEAD` present. A tented merge task therefore cannot conclude a merge by any path, and the record says nothing about it.

3. **BLOCKING · design · D4** (`decision-record.md:81`, `:86`). The hooks the shim runs "as git would" refuse their own `git add`.
   - Pinned in `.scratch/hookenv` on git 2.53.0, linked worktree: `pre-commit` and `commit-msg` run with `GIT_DIR=<common>/worktrees/wt` and `GIT_INDEX_FILE=<...>/index` set.
   - A hook that re-stages files, such as a formatter or a lint-staged-style hook, runs `git add`.
   - D4 refuses a forwarded subcommand run with `GIT_DIR` or `GIT_INDEX_FILE` set, so the hook fails and the commit stops.
   - Even without that refusal, the index those variables name is the tent's own; how a hook's index or message edits reach the host commit is unstated.
   - `prepare-commit-msg` can abort a commit, yet D4's bound counts it among the hooks that do not run (the non-gating ones).

4. **MEDIUM · design · D6** (`decision-record.md:127`, `:138`). The embedded-repository refusal is racy, its premise is unpinned, and `commit -a` escapes it.
   - Race: the tent writes the worktree freely, so it can create `sub/.git` after the facts are read and before the host's `git add -A`.
   - Premise: in my probe on git 2.53.0, an outer `git add -- sub/a`, `add -u` and `add -A` over a nested repo whose own config defines `filter.evil.clean`, picked by `sub/.gitattributes`, ran no filter. Only the inner repo's own `add` ran it.
   - So the record's premise (the `gitexec/doc.go` claim that a nested repository's filter still runs) has no stated reproduction for the host's forms.
   - `commit` with `-a` also stages on the host, and the rule names only "a stage".

5. **MEDIUM · design · D7** (`decision-record.md:148-150`). The host's unconfined `git add` and `reset --hard` checkout work in a tree the tent writes concurrently, and the record states no bound for symlink swaps.
   - git's checks against a symlinked leading path are check-then-use.
   - A swapped directory can let the host checkout write, or the host `add` read, outside the worktree. Examples: `~/.local/state/lym`, which holds the git hooks lym runs, or a key file staged into a blob the tent can then read.
   - Not demonstrated: it needs a timed race. D5 and D7 bound only argv, config and environment, not filesystem resolution.

6. **MEDIUM · design · D2** (`decision-record.md:36`, `:55`). The resolver cannot tell which directory is the session's shim directory when lym runs from another binary.
   - The shim directory is keyed by the starting binary's path.
   - An agent's own build of lym inside the tent (`go build -o ./lym ./cmd/lym`, or `go run`) keeps the session's PATH and has a different `selfexec.LymBinary`.
   - If the resolver skips only the directory keyed by its own binary, it finds the session's shim first. lym's `-c` git calls then hit the shim and are refused.
   - The record never says how the resolver recognises the shim directory.

7. **MEDIUM · design · D10** (`decision-record.md:182`). `lym webster reset --to report-head` writes the code store from inside a tent.
   - `internal/webstercli/doc.go`: "except report-head, which Master runs inside its run".
   - `internal/fabricengine/destroy.go` `ResetPairCode`: a fetch, then `moveRemoteTaskBranch`, then `resetHardTo(…, f.code, sha)`.
   - Master is a shuttle-started LLM session, so it is tented when tenting is on. After D8 this verb fails mid-run.
   - The support log's "only `lym fabric` write verbs" is a claim with no recorded evidence.

8. **LOW · design · D3/D4** (`decision-record.md:63-64`, `:81`).
   - Expanding the alias of a non-builtin, including external `git-foo` commands, needs a config read, which contradicts "no extra git process".
   - The global options `--git-dir` and `--work-tree` are not refused on forwarded subcommands, though the matching environment variables are. Routing by `-C` alone then forwards to the caller's worktree whatever repository those options named.

9. **LOW · design · D1/D6** (`decision-record.md:37`, `:140`).
   - "Leaves an existing one unchanged": a script written by an older lym at the same binary path is never replaced, even if the script's contract changes.
   - The reflog lines tents could write before D8 survive its landing, so "trustworthy once D8 is in force" does not cover existing state on `lyt`.

10. **LOW · consistency · D5** (`decision-record.md:111`). Today's creel client answers a dropped or timed-out exchange after accept with "take the run's id from a list of the runs, or call lym shuttle join <id>" (`internal/creelengine/brokercall.go:62-63`).
    - That is the wrong way forward for a git request.
    - The record does not say the client's message changes for the git verb.

**Tool calls**
- Built `.scratch/gitcheck-bound-breaker` to probe a symlinked stage directory and nested-repository filters under an outer add; no pinned result covered either.
- Grepped raw git spawns outside gitexec and read `ResetPairCode` and the store's alternates; this checks D2's reads-only claim and D10's webster reset path.
- Grepped `tenterreach.go`'s probe and the broker client's retry, for D9's probe and D5's retry claims.
- Read `creelengine` `Client.Broker`'s retry loop, for what happens after the daemon has accepted.
- Ran `rm -r` on the throwaway repository.

Throwaway repository created: `.scratch/gitcheck-bound-breaker`, now removed.
