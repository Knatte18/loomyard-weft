```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced every function and branch the diff adds or changes with concrete inputs and reported what came out wrong.

**Each function or branch, the case I ran, and the result**

- `areaengine.CheckWorktreeName`: tried `""`, `.`, `..`, `x/wt`, `a\x00b`, `a;b=c` and `-e`. It refuses the first five and accepts the last two. Correct.
- `areaengine.WindowTitle`: tried `a;b=c d.e_f` (gives `abcd.e_f`) and `tåsk` (gives `tsk`). Correct.
- `areaengine.IsCommitID`: tried 40 and 64 lowercase hex, uppercase hex, a short id and `--upload-pack=…`. Correct.
- `supervisor.window`:
  - A name that is a symlink: `OpenBeneath` fails with ELOOP and the verb refuses. Correct.
  - A name made only of stripped characters: the title is empty and the verb refuses. Correct.
  - Konsole starts but `place-window` fails to start: the verb refuses saying the window did not open, although it is open. Finding F3.
- `supervisor.hibernate`: the function returns an error, and the refusal names the way forward. Correct. It runs under `runOwnChild`, so the reaper does not take the exit status of `CombinedOutput`. Correct.
- `supervisor.recordDeploy`: tried a short id (refused) and a full id (the pending field is overwritten). Correct.
- `askFromInside`: a refusal comes back as an error, and a dial error is passed on. Correct.
- `OpenWorktree` / `ChdirWorktree`:
  - Hub given through a symlinked ancestor: the readlink path's parent is not the hub root, so it refuses. Correct.
  - Worktree deleted after the open: readlink gives a path ending in ` (deleted)` and it refuses. Correct.
  - Symlink swapped in at `wt`: `openat2` fails with ELOOP before `fchdir`. Correct.
- `areacli.openHostWindow` / `startHostProcess`: Konsole missing from PATH gives an error. Both children are reaped by the supervisor's `Wait4(-1)` (supervisor_linux.go:192). Correct, apart from F3.
- `areacli.hibernateMachine`: an empty output on failure gives `lines == [""]`, so there is no index panic. Correct.
- `deployTargetOf`, `validRepository`, `validBranch`:
  - Missing keys are listed together. Correct.
  - Repository values `o/..`, `o/.` and `-x/y`, and branch values `a..b`, `a/`, `a.lock` and `-b`, are all refused. Correct.
- `fetchDeployBranch`:
  - No `.git`: it clones, then fetches with an explicit URL and refspec. Correct.
  - Stat fails with an error other than ErrNotExist: it skips the clone and the fetch fails with gitIn's way forward. Correct.
- `holdsCommit` / `commitOnDeployBranch`: a git failure that is not a missing object (corrupt clone, bad directory) is read as "not held". The refusal then says the commit is not on the branch and points to waiting for the push. Finding F2.
- `recordDeployedSince`: tried a non-hex value (refused) and a commit the clone does not hold (refused). Correct.
- `deploy`:
  - `--drop` with no area file: the pending field is cleared. Correct.
  - Nothing pending and no `--since`: answers "no deploy waits" before any git call. Correct.
  - `--since` with nothing pending: records the commit, then answers that nothing waits. Correct.
- `deployPending`:
  - A commit off the branch is refused before the missing-deployed refusal. Correct.
  - Answer `n`, EOF without a newline, or `yes`: handled. Correct.
  - The deploy command fails: neither deployed nor pending is changed. Correct.
  - A landing records a new pending commit during the deploy: the final update keeps it. Correct.
- `showDeployChanges` / `checkoutDetached`: run against the `--no-checkout` clone with `--force --detach`. Correct.
- `runDeployCommand`:
  - `AREA_PROBE_VAR=&lt;hub&gt;/x` is dropped. Correct.
  - `PATH=/usr/bin:&lt;hub&gt;/bin` is kept, hub entry included. Finding F1.
  - `PATH=&lt;hub&gt;/bin:/usr/bin` drops the whole PATH. Finding F1.
- `placeHostWindow` / `hostPlacementRequest` / `recordUnplacedHostWindow`:
  - Called from inside an area: it returns with a Warn. Correct.
  - `NewRunner` fails: the window is recorded and settled. Correct.
  - The Worktrees list may hold a duplicate name, which is harmless. Correct.
- `placeWindowCmd`: when `CwdFrom` fails it still exits 0, as its doc says. Correct.
- `reedcli.attachFromHost`:
  - Only some of the three flags given: refused. Correct.
  - `--worktree ""`: `CheckWorktreeName` refuses it. Correct.
  - Hub `hub/../hub`: refused. Correct.
  - A hub key that is not the hub's: refused. Correct.
- `reedcli.windowFromInside`:
  - A directory outside any worktree: refused. Correct.
  - A worktree of another hub: refused by the key check. Correct.
  - The direct-child check can never fail. Finding F4.
- `reedcli` window inside an area: `HostProc().Self()` fails and the error goes to the envelope. Correct.
- `reedcli` pre-run skip: plain `attach` with no flags falls through to the old path. Correct.
- `battencli.RecordAreaDeploy`:
  - Runs outside an area: it fails, and the row is Stuck naming the step. Correct.
  - `HeadSHA` fails: the error is passed on. Correct.
- `battenshed.recordAreaDeploy`:
  - The record fails: Stuck, and no push is asked. Correct.
  - The push request fails: Stuck "deploy held" with the pending commit already recorded; a rerun records it again. Correct.
- `hibernatecli.hibernateMachine`:
  - `Self()` fails: the error is wrapped. Correct.
  - Inside an area: the verb is asked. Correct.
  - Outside an area: `runHibernate`. Correct.
- `idecli` pre-run:
  - Subcommand run inside an area: refuses before `Resolve`. Correct.
  - `Self()` fails: refuses. Correct.
- `termwindow.KonsoleSeparateArguments`: tried a nil argv. Correct.

**Findings**

- **F1 — MEDIUM, design, `internal/areacli/deploygit.go:586-589`.**
  `runDeployCommand` treats a list-valued variable as a single path, so a hub directory can reach the host deploy.
  - A variable whose first entry is outside the hub is kept, even when a later entry is under the hub root. For example, `PATH=/usr/bin:&lt;hub&gt;/bin` is kept because `filepath.Rel` returns `../usr/bin:&lt;hub&gt;/bin`. The area-written `&lt;hub&gt;/bin` then sits on the PATH of the deploy run on the host.
  - A variable whose first entry is under the hub drops every entry, including the host ones.
  - This contradicts D13: the deploy runs "with the host's toolchain … never the area's".
  - Evidence: `internal/areacli/deploygit.go:586-589`, `internal/areacli/hub.go:102-108`.
- **F2 — LOW, design, `internal/areacli/deploygit.go:523-530, 533-543`.**
  `holdsCommit` reads every `*gitexec.GitError` as "not held".
  - A failing clone (corrupt objects, an unreadable `.git`) therefore gives "the pending commit … is not on the fetched branch".
  - The way forward then says to wait for the landing's push or `--drop`. It should give the remove-the-clone way forward that `gitIn` gives, so the error is misreported.
  - A `merge-base` failure with an exit code other than 1 comes back without a way forward.
  - Evidence: `internal/areacli/deploygit.go:523-543`.
- **F3 — LOW, design, `internal/areacli/hostexits.go:703-712` (diff 001) and `internal/areaengine/hostexits.go:175-178` (diff 003).**
  When Konsole has started and only the placement child fails to start, `openHostWindow` returns an error.
  - The verb then refuses with "open a window on the worktree … failed; way forward: run `lym reed attach` there from a host shell".
  - The window is in fact open and attaching. The caller gets a failure envelope and may open a second window.
  - Evidence: diff 001 lines 703-712, diff 003 lines 175-178.
- **F4 — NIT, design, `internal/reedcli/areaattach.go`, `windowFromInside` (diff 008 lines 85-87).**
  The check `filepath.Dir(location.WorktreePath()) != location.HubPath` can never fail.
  - `WorktreePath()` is `Join(HubPath, WorktreeName)` (`lymcwd.go:58-60`), and `WorktreeName` is one element.
  - Its refusal "the worktree … is not directly under the hub root" is unreachable. The supervisor's `OpenWorktree` is the real check.
  - Evidence: `internal/lymcwd/lymcwd.go:58-60`.

**Tool calls**

1. A grep of `internal/areaengine/env.go` for the area's cache and temp variables, and of `internal/proc` for `Detach`. The manifest did not include `env.go`'s values or `proc.Detach`, and I needed them to judge the environment filter and the detached children.

I created no throwaway repositories.
