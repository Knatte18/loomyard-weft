```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's purpose.

**Findings**

- **BLOCKING (D6, D7, D8): the check on HEAD can be raced, so a brokered commit or reset can move another branch.**
  - D8 leaves `${git_dir}` writable, and HEAD is in it. `Decide` is pure over facts gathered before git runs. D7 then runs the porcelain `git commit` or `git reset` in the worktree, and both re-read HEAD.
  - Case: the agent runs `git commit -m x` while a background loop writes `${git_dir}/HEAD` back and forth between `ref: refs/heads/<task>` and `ref: refs/heads/main`. Writing the file directly skips git's check that `main` is checked out elsewhere.
  - The handler reads HEAD as the task branch, and `Decide` allows the commit. The loop then flips HEAD, and the host's `git commit` advances `refs/heads/main`. The same works for `reset --hard`.
  - Tenter's freeze holds the tent only while each git child runs, not across the gap between reading the facts and running git, and only for `git_check` starts.
  - This defeats the Goal's "cannot move a branch it does not own".
  - Fix: the host names the ref explicitly. It builds the commit against the tip it checked and updates `refs/heads/<own branch>` only if that tip has not moved (as `git update-ref <ref> <new> <old>` does), never through HEAD. Reset does the same on the branch ref.

- **MEDIUM (D1): one shared shim script can point at another hub's lym.**
  - D1 writes the script under the per-user state directory. It execs `selfexec.LymBinary`, which is `os.Executable` of whichever unconfined starter wrote it last.
  - Case: two hubs, or a hub and the trial hub `lyt`, run different lym binaries. Hub A's start rewrites the script, and hub B's running sessions then exec A's lym. That binary may lack `gitshim` or speak a different broker request shape, so B's commits fail.
  - The rewrite on every start and revival is also not stated as atomic, so a session can exec a half-written script.
  - Fix: key the shim directory per lym binary or per hub, as `lymdirs` names it, and write it by rename.

- **LOW (D4, D6): path-form reset gets the floor rule it does not need.** Case: `git reset HEAD~5 -- foo.go` with `HEAD~5` below the floor. D6's floor rule refuses it, though the path form writes only the index and moves no ref. Limit the floor rule to resets that move the ref.

- **LOW (D4): `git commit <pathspec>` has no stated outcome.** Case: `git commit -m msg a.go`, which commits only `a.go`. D4 lists no pathspec argument for `commit` and no refusal for it. Its "any other flag" covers flags, not arguments, so the commit op cannot express it and the outcome is unstated.

- **LOW (D5): a timeout after the daemon accepted can hide a landed commit.** Case: the commit lands on the host, but the exchange passes the keep-warm cap before the answer arrives. The shim exits non-zero, and an agent that re-runs `git commit --allow-empty -m` or `-am` makes a second commit. The record does not say what the shim prints in this case, for example to read `git log` before retrying.

- **LOW (D3): "with no extra process" is inexact.** Even a pass-through still runs `sh` and the lym binary before the real git. D3 means no extra git read. The figure in the acceptance criteria measures the cost, so this concerns the wording only.

**Per decision: the case used, and whether the purpose is met**

- **D1, met with the MEDIUM above.** An agent's Bash runs `git status`. The env file keeps the shim directory first on PATH, the script execs lym `gitshim`, and the shim passes the call through.
- **D2, met.** An in-tent `lym gate test` calls gitexec, which finds the real git past the shim directory and runs reads only.
- **D3, met.** `git -C .scratch/r commit -m x` resolves to another common dir and passes through. `git -C _lym commit` resolves to Bolt's store and passes through.
- **D4, met apart from the LOW gaps above.** `git commit -qam "msg"` becomes a commit op with all set and the message as text. `git stash` is refused with a way forward.
- **D5, met.** The stage op carries a worktree-relative directory and pathspecs. The daemon's answer passes git's exit status through, and the shim exits with it.
- **D6: not met, see the BLOCKING finding.** It also has the path-reset LOW.
- **D7: not met while it runs porcelain through HEAD.** It is otherwise met: hooks, overrides and the freeze apply, and the identity comes from the operator's global config.
- **D8, met as a backstop.** `/usr/bin/git update-ref -d refs/heads/main` inside the tent fails with EACCES under the `[read]` common dir, and writes to the index in `${git_dir}` still succeed. Keeping `${git_dir}` writable is what feeds the BLOCKING finding.
- **D9, met.** An old approved policy that can write `refs` is refused, naming `_tenter/` and `lym tenter approve`.
- **D10, met.** A tented `lym fabric commit` refuses at the tent mark, before any git call.
- **D11, met.** The note in `closed-area` records the Bolt store gap.

**Tool calls**

- Grepped `internal/shuttleengine/tentaccount.go` and `internal/selfexec/binary.go`, to learn how the tent's environment is merged and what `LymBinary` resolves to. My context lacked both, and the D1 walkthrough needed them.
