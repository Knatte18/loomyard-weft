```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's stated purpose.

**Decisions walked**

- **D1:** a Claude session starts tented, the shim dir is prepended to PATH, and the agent's `go test` spawns `git`. Purpose met.
- **D2:** an in-tent `lym gate test` makes a `gitexec` spawn through the shared resolver, which skips the shim dir. Purpose met. I grepped `internal/verifytree`, `gateslot`, `gatecli` and `tiergate` for writes to the code store and found none.
- **D3:** `git -C .scratch/x commit -m a` resolves a common dir that is not the code store, so it passes through. Purpose met.
- **D4, hooks:** `git commit -am x` with a `pre-commit` hook that runs `git add -u`. Purpose not met (finding 3).
- **D4/D5/D7, `commit -a`:** the agent edits a tracked file and runs `git commit -am x`. Purpose not met (finding 4).
- **D5:** a `stage` request with pathspecs after `--` from a subdirectory `-C`. Purpose met.
- **D6:** `git reset --hard HEAD~1` on an unpushed commit, with the floor at the tracking tip. Purpose met.
- **D7:** a commit whose HEAD is flipped between the facts and the run. Purpose met by the compare-and-swap.
- **D8 / D9:** an old approved policy probes `refs` as writable, and the start is refused. Purpose met.
- **D10, merge task:** a merge task's darn writer runs `lym fabric merge-in` in a tent. Purpose not met (finding 1).
- **D10, webster reset:** the tented Master runs `lym webster reset --to report-head`. Purpose not met (finding 2).
- **D11:** filing the note. Purpose met.

**Findings**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D10.
   - Summary: under D10, every agent-run `lym fabric` write path refuses inside a tent, so merge tasks and the LLM driver's repairs can no longer run.
     - A merge task's darn writer is told to run `lym fabric merge-in`, `merge-stage` and `merge --continue` in its own worktree.
     - The LLM driver guide's repairs use `lym fabric remove`, `lym fabric merge-in` and `git -C <repo> branch -D <branch>`. D4 also refuses the last of these.
   - D10 says the in-tent verbs write nothing in the code store and offers only the host shell as the way forward, so it says nothing of these flows.
   - Evidence:
     - `internal/beamcli/mergeparent.go` `mergeParentBody`.
     - `internal/fabriccli/doc.go` Merge section ("A merge task's darn writer may run these verbs in its own worktree").
     - `contracts/stencils/shed/shed-template-driver-guide.md:22-44`.

2. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D10.
   - Summary: `lym webster reset` moves the code store's task branch, but it is neither refused nor brokered under D10.
     - It goes through `fabricengine.ResetPairCode`, and it can move the remote task branch before the checkout.
     - Webster's Master is told to run it as its recovery step. The verb exists so that "an agent that is denied `git reset --hard` still has a way to recover".
     - Inside a tent after D8, it fails on the grant partway through. Its own error then reports "moved the remote task branch but not the checkout".
   - D10's list of in-tent verbs leaves it out.
   - Evidence:
     - `internal/webstercli/reset.go:9`, `:148-152`.
     - `contracts/stencils/webster/webster-template-master.md:198-200`.

3. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D4 (hooks bullet).
   - Summary: D4 says the shim runs `pre-commit` and `commit-msg` "as git would", but states no environment, no message file and no way back for changes a hook makes. Git's observed behaviour clashes with the rest of the design:
     - **Self-refusal:** git sets `GIT_INDEX_FILE` for both hooks, so a hook's `git add` hits D4's own refusal of forwarded subcommands run with location variables set.
     - **Unstaged index under `-a`:** git points `GIT_INDEX_FILE` at `index.lock` after staging. In the shim, the hooks run in the tent before the broker stages on the host, so they check the unstaged index.
     - **Message edits:** `commit-msg` gets `.git/COMMIT_EDITMSG` and its edits reach the commit. D4 does not say the shim reads the edited file back before sending.
     - **`prepare-commit-msg`:** git also runs it, and D4 does not list it.
   - Observed: git 2.53.0 in a throwaway repository gave:
     - `pre-commit: GIT_INDEX_FILE=.git/index`
     - under `-a`: `GIT_INDEX_FILE=…/.git/index.lock`
     - `commit-msg: arg=.git/COMMIT_EDITMSG`
     - a commit message of "two extra" after the hook appended text
   - Evidence: `decision-record.md` D4, the bullets on hooks and on location variables.

4. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D7 (commit bullet).
   - Summary: D5's commit request carries an "all" switch for `-a`, `-am` and `-qam`, but D7's host commit only "writes a tree from the worktree's index".
     - Walkthrough: edit a tracked file, run `git commit -am x`, and the host writes the index tree, which lacks the edit.
     - D7 names no step that stages the tracked changes on the host first, as `add -u` from the worktree root would.
     - The order of that staging relative to the in-tent hooks (finding 3) is also unstated.
   - Evidence: `decision-record.md` D5 (commit fields), D7 (commit bullet), D4 (the `-a` forms are forwarded).

Throwaway repository: I created `.scratch/gitcheck-walkthrough` and removed it.

Tool calls:
1. A throwaway repository's commit hooks, to pin the hook environment and message file git 2.53.0 gives; the context had no observed result.
2. Removed the throwaway repository, and grepped the gate packages for writes to the code store; the manifest did not cover gate code.
3. `internal/webstercli/wiring.go` around line 288 and a grep of reset.go, to see whether webster's verbs run inside a tent and how reset moves the ref; my context lacked both.
4. `internal/webstercli/reset.go` header and ref-moving step, to confirm that the reset writes the code store through fabric and can move the remote first.
