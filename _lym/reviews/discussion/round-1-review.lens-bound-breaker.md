```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guarantee and existing-code claim in the decision record with a concrete counterexample.

**Claims attacked**
- D5: board `done` reaches origin only after the parent push lands. **Broken.**
- D5 and its criterion: a local landing returns done while origin is unreachable. **Broken.**
- D5: a lagging parent is fast-forwarded and a diverged one is refused. **Broken:** a parent that is ahead of origin, which is the owed-landing case, has no rule.
- D9: ignore rules are read from the first parent's tree. **Broken:** git has no such evaluation, and the motivating case is not covered.
- D9 bound: only previously ignored build output is removed. **Broken:** an ignored nested repository is in reach, and so is "every resume".
- D7 bound: reachability from a local branch or reflog separates lym's commits from hand commits. **Broken** for a pulled-then-reset hand commit.
- D7: "each path the change description of `pr-modes-no-agent` names". **Broken:** the entry does not resolve on this hub's board.
- D3/D4: a refused target leaves the ledger while the all-clear and `sync:` stay truthful. **Broken.**
- D6 bound: only network-class stops loop, and a permanent failure leaves at once. **Held.** GitHub rate limits are non-transient (`internal/githubclient/transient.go:30`). An SSH publickey denial matches no transport phrase. A host that never resolves loops, but that is the stated, accepted bound.
- D12: issue #218's hold is lifted for a pair standing here. **Held.** `internal/pairteardown/runread.go:257-265` sets `CodeTipMissing` only when the local branch lacks the tip.
- D8: a held push lock is handed to the pusher and the run starts. **Held** against the owner-machine rule.
- D13: the dobby's landed-pair teardown waits for both tips on origin and no owed parent push. **Held**, no counterexample found.
- D10: no gate package reads origin. **Not attacked** (no tool budget left).

**Findings**

1. BLOCKING · design · `decision-record.md` D5 (line 98) with D1 (lines 43, 47-48)
   - Summary: the ordering promise "the board `done` only once the parent push landed" breaks.
   - Today's `done` write is `board.SetStatusPushed` (`internal/loomcli/landingdeps.go:236-244`), a commit on the one board branch.
   - Once that commit is local, any push of the board branch carries it before the parent lands:
     - another run's board write, whose `SpawnSync` (`internal/boardengine/spawn.go:23`) D1 turns into a wake of the board target's pusher;
     - one of the synchronous board pushes D1 keeps: the owner write, `internal/hubreconcile/walk.go`, `internal/tendercli/deps.go`.
   - The record never says when or where `done` is committed, so nothing holds it back.
   - Counterexample: run A lands with origin's parent push owed. Run B's owner write pushes the board, and origin reads A as done while A's parent lacks its work.

2. BLOCKING · design · D5 (line 95) and the D5 criterion (line 228)
   - Summary: a second local landing on a parent whose first landing push is still owed halts Stuck.
   - That parent is *ahead* of origin's. `syncParent` refuses `fabriclayout.ParentAhead` with "the local parent branch … is ahead of its upstream" (`internal/landingshed/finalize.go`, the `ParentAhead` case after `ReadParentTips(true)`).
   - D5 names only the lagging and diverged cases.
   - So during an outage every later local landing on that parent stops, the opposite of D5's "Other runs keep committing" and the Goal.

3. BLOCKING · consistency · D5 criterion (line 228) against D6 (line 115) and the Finalize origin reads
   - Summary: "returns done while origin is unreachable" cannot hold.
   - The owner check's reconcile reports `report.Unreachable` (`internal/landingshed/finalize_owner.go:53`). D6 turns that into a `git-transport` stop that is re-stepped without end, so the landing waits instead of returning done.
   - `syncParent` also fetches through `ReadParentTips(true)` and returns its failure as a plain error with no transient class (`finalize.go` `syncParent`, "read the tips of parent branch").
   - The record states neither what the fast-forward does when origin can't be read nor how the criterion squares with D6.

4. BLOCKING · design · D9 (lines 147-154)
   - Summary: git cannot evaluate ignore rules "from the first parent's tree", and the case issue #242 describes is the one that fails.
   - `git check-ignore` takes no tree or revision source, only `--no-index`/`--index` (git 2.53.0 help output).
   - Pinned in a throwaway repo:
     1. Tracked `proj/.gitignore` holds `bin/`, and `proj/bin/x` exists: `git status --ignored` reports `!! proj/bin/`.
     2. After a commit deletes `proj/.gitignore` and `proj/a.txt`: `git status` reports `?? proj/`, and `git check-ignore -v proj/bin/x` exits 1.
   - A project's own nested `.gitignore` is deleted with the project, so git's working-tree evaluation no longer ignores its build output.
   - The design therefore needs a hand-built gitignore matcher over tree blobs (nested files, negations, `**`). The record neither names nor pins that.
   - It is also silent on exclude sources outside the tree: `.git/info/exclude` and `core.excludesFile`.

5. MEDIUM · design · D9 bound (line 151)
   - Summary: the bound lets through more than build output.
   - An ignored nested git repository, or a directory holding one, under a directory the merge emptied counts as "untracked files … the rules ignore". Its uncommitted work would be removed.
   - "Again on every resume" never says how the merge commit is found once fixer commits sit on top of it (HEAD is then no merge), or after a second merge-in.

6. MEDIUM · design · D3 (lines 70, 73, 76) and D4 (line 86)
   - Summary: a refused target with only-local commits produces a false all-clear and `sync: 0m`.
   - D3 drops a refused target from the ledger, and only "the dobby tick's ahead check when it starts a pusher" writes it back.
   - The start refuses while a refused-push record stands (`internal/runpusher/start.go`, `start`: `refusedPushStands`), so the entry never returns.
   - Once the other targets land, the dobby posts "every branch is pushed" and the bar reads 0 minutes, while the refused branch is unpushed. That defeats D4's stated purpose of showing before a machine switch whether work is still only local.

7. MEDIUM · design · D7 bound (lines 129-131, 136)
   - Summary: reachability from a local branch or reflog does not separate lym's commits from hand commits.
   - Pinned in a throwaway repo: after `git pull --ff-only` brings in a commit made elsewhere, `main@{0}: pull -q --ff-only: Fast-forward` sits in the reflog and `git branch --contains` lists `main`.
   - Counterexample: the hand commit is pushed to the task branch on GitHub. An agent, whom D10 tells it may push, pulls, then resets or rebases it away locally. The reflog still reaches the commit, so `resetUnnamedTip` resets origin past it.
   - The reverse fails as well: once the reflog expires, lym's own dropped commits read as hand commits.
   - The git behaviour the rule rests on ("every fetch fills them with origin's commits") is stated without a pin.

8. LOW · consistency · D7 (line 132)
   - Summary: "each path the change description of `pr-modes-no-agent` names" binds a set nobody can read.
   - `lym board get '{"slug":"pr-modes-no-agent"}'` returns `task: null` on this hub, so which push paths the guard covers is unresolved.

**Tool calls**
1. Throwaway-repo git check of ignore evaluation after a deletion, plus `git check-ignore -h`. My context had no pin for D9's or D7's git behaviour.
2. Reflog and `branch --contains` after a pull of a commit made elsewhere, plus `gitexec.IsTransportFailure`. These pin D7 and the D6 classification, which my context lacked.
3. `internal/gitexec/transport.go` phrases and `internal/shedtransient` GitHub branch. These are one hop past the D6 and D7 classifiers.
4. `githubclient.IsTransient`, the `MarkTaskDone` wiring site and the `internal/runfsm/act.go` code-tip lines. These check D6's 403/rate-limit handling, D5's `done` write and D12's claim.
5. `internal/loomcli/landingdeps.go` lines 225-262. These show how `done` is written and pushed.
6. `rm -r .scratch/gitcheck-bound-breaker`, cleanup.

Throwaway repository created and removed: `.scratch/gitcheck-bound-breaker`.
