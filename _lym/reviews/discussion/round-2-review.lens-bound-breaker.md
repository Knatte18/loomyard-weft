```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked the bounds, guarantees and code claims in `decision-record.md`.

**Claims attacked**
- D1, pull's fast-forward case "at most 10", with its list of processes: **broken** (finding 1).
- D2, "the working tree's status stays one `git status` per side and phase": **broken** by the destruction gate's own status probe (finding 1).
- D1, giving each verb call its own trace2 directory and reading the count "once every process started in the call's trace2 directory has written its exit event", so that "moving work into a child is then no cut": **broken** (finding 2).
- D2 and D1, "Config and remote URL reads run in-process" without changing what a verb decides (D8): **broken** for the remote URL that reconcile reads (finding 3).
- D2's fetch bound, at most once per phase: **held** for top-level processes. The records-side `git pull --ff-only` fetch is a child of `git pull`, not a field read (`internal/gitrepo/pull.go:40`).
- D4, `cmd/lym/destructiveguard_test.go` "still sees every destructive primitive": **held**, but only through the Review criterion. The guard bans spellings only (`cmd/lym/destructiveguard_test.go:74-75`), and D4's criterion covers this.
- Constraints, the builder cap at 2,001 and the line figures 54,685, 34,584, 7,714 and 757: **held**, measured at `0e4f21e36`.
- D4, the observed output of `rev-list --left-right --count`: **held**, pinned in the record.
- Constraint on the `refStorage` fallback: **held**.
- D4 Notes arithmetic, 17,500 + 20,101 + 0.6k + 1.5k ≈ 39,700: **held**.

**Findings**

1. **MEDIUM, design, `_lym/discussion/decision-record.md:45-48`.** The list of 10 processes for pull's fast-forward case leaves out the destruction gate's live status probe and wrongly includes a reanchor commit.
   - Pull moves the code side with `ResetHard` through `resetHardTo` → `checkPathRequest` → `checkPathDirtiness` → `worktreeDirty`. That spawns its own `git status --porcelain --untracked-files=no` (`internal/fabricengine/destroy.go:2187-2191`, `:883-912`; `internal/fabricengine/dirtiness.go:44-54`).
   - D3 keeps that gate "as today", and PATTERN-fabric-core says the core's action never replaces a probe made just before acting.
   - So the code side alone runs: fetch, count, owed-tips count, status, the gate's status, reset. That makes two statuses on one side in one phase, which also breaks D2's "one `git status` per side and phase" (record:76).
   - Separately, the fast-forward path emits only the reset (`internal/fabriccore/pull.go:356-360`). `ActionReanchorCommit` is emitted only on the rewrite path after the index rebuild (`pull.go:397`). The listed reanchor commit is therefore not in the fast-forward case, and the list does not describe the case the cap binds.

2. **MEDIUM, design, `_lym/discussion/decision-record.md:37` and `:41-43`.** The way D1 assigns a detached child's git processes to a verb call can close the count early and can mix calls up.
   - The detached pusher is a `lym` child, not git (`internal/fabricengine/spawn.go:63-69`, `pushSpawnCommand` → `fabriclayout.PusherCommand`). It writes no trace2 event of its own.
   - Counterexample: the pusher waits on the pause gate or the pair push lock before its first git. At that moment every git process in the call's trace2 directory has written its exit event, so the count closes and the child's later pushes go uncounted.
   - The pusher also belongs to the hub, and "the pusher's next start carries" earlier commits (`spawn.go:125-127`). One call's pusher can therefore push another call's commits, putting git processes in the wrong call's directory.
   - So "moving work into a child is then no cut" does not hold. The rule needs to wait on the child process exiting, for example through its `runproc` record, not on trace2 exit events.

3. **LOW, design, `_lym/discussion/decision-record.md:66-69` (D2 config bullet) and `:48`.** Reading the remote URL in-process changes the URL that reconcile compares when `url.<base>.insteadOf` is set, and the record pins no tool fact for this.
   - `reconcileWarpBinding` reads the warp origin with `git remote get-url origin` (`internal/fabricengine/reconcile.go:252-254`), which applies `insteadOf`.
   - go-git's `RemoteURL` returns the raw `remote.origin.url` (`internal/gitrepo/remote.go:47-61`). `Repository.Config` also skips global config, where `insteadOf` usually lives.
   - Observed on git 2.53.0 in a throwaway repository with `url.https://github.com/.insteadOf gh:`: `git remote get-url origin` printed `https://github.com/org/repo`, while `git config --get remote.origin.url` printed `gh:org/repo`.
   - Moving the read in-process thus changes the origin that the warp-binding comparison judges. The record neither states nor bounds this, though D8 promises what a verb decides stays.

**Tool calls**
- Read the definition of `PullWeft` and searched for how detached children are spawned and given an environment: my context lacked how the weft side's fast-forward runs and how a detached child starts.
- Read `internal/fabricengine/spawn.go:60-175` and `gitrepo.Repo.Pull`: my context lacked whether the pusher is git or `lym`, who owns it, and its spawn path.
- Ran the `get-url` vs `config --get` check under `insteadOf` in a throwaway repository: the record pins no fact for this. The first attempt was refused by the shell guard and ran nothing.
- Removed the throwaway repository.

I created one throwaway repository, `.scratch/gitcheck-bound-breaker`, and removed it with `rm -r .scratch/gitcheck-bound-breaker`.
