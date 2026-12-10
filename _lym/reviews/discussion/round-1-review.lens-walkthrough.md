```yaml
lens: walkthrough
outcome: reported
```

Lens walkthrough: I ran each Decision's mechanism end to end on one concrete case.

**Per-decision list**
- D1, plain `git commit` on a pair's code branch with the records side level: purpose met only if `RunCommitsAhead` changes. Today it reports the code side ahead only through the records tip's named code tip (`internal/fabricengine/pusherreads.go:111-141`). D1 states the new rule but never names that read as the one to change. A branch with no origin tracking ref has no case in the "ahead of its origin tracking ref" rule.
- D2, three failed pushes, then a landed push, across two pusher processes: purpose met.
- D3, a refused code push on a pair: the target leaves the ledger, and the summary and all-clear never count it. Purpose met for notices; D4's purpose is missed (see D4).
- D4, a refused target whose code exists only locally: the bar reads `sync: 0m` (no owed target) while work is still only local. Purpose missed.
- D5, local landing with origin unreachable: purpose missed. The landing never reaches the merge (via D6's owner-check wrap), and the board `done` write is a synchronous push.
- D6, PR landing with the GitHub API down for 10 min: purpose met (waits, no halt note).
- D7, a hand commit added on GitHub, then the pair pushed: purpose met (the commit is reachable from no local ref or reflog, so the push is refused).
- D8, push lock held past 30 s at catch-up: purpose met.
- D9, a merge-in that deletes `proj/` together with its nested `proj/.gitignore` (`bin/`), leaving `proj/bin/out.dll`: purpose not shown to be reachable. No git read named in the record evaluates rules from a tree.
- D10, D11, D12: prose or test closure, purpose met.
- D13, Worktree-Teardown with origin unreachable: purpose met.

**Findings**

1. **BLOCKING · design** · `_lym/discussion/decision-record.md` D5, D6, and the D5 acceptance criterion
   - **Summary:** the "local landing returns done while origin is unreachable" criterion can't be met under the record's own rules.
   - **Walk:** Finalize runs `ownerChecks` before the merge. That runs the run-scope reconcile against origin, and today halts on `report.Unreachable` (`internal/landingshed/finalize_owner.go:47-55`). D6 turns that into a `git-transport` stop that is waited out without cap, so the merge is never reached.
   - **Also:** `syncParent` reads `ReadParentTips(true)`, which fetches (`internal/loomcli/landingdeps.go:649`, `internal/landingshed/finalize.go:612`). A failed fetch returns an error before the merge, and D5 never says what the fast-forward does when origin can't be read.
   - **Fix:** either say the landing waits (and drop "returns done while origin is unreachable" from Goal and the criterion), or decide how the owner check and the parent-tip read pass offline.

2. **BLOCKING · design** · `_lym/discussion/decision-record.md` D5 and D1
   - **Summary:** the board `done` write is a synchronous owner-style push that D5 never moves to the landing target.
   - **Walk:** `markTaskDone` calls `board.SetStatusPushed` (`internal/loomcli/landingdeps.go:238-244`, `internal/boardengine/board.go:244`). That commits and pushes the board on the spot, so with origin unreachable it errors and Finalize re-steps instead of returning done.
   - **D1 overlap:** D1 keeps "the board owner write" synchronous and makes every other board write a board-branch target, a different target from the landing target. So "the landing target pushes the board `done` only once the parent push landed" has no path. Either the write stays synchronous (D5's purpose fails), or it goes to the board pusher, which can push `done` before the parent and break D5's ordering promise.
   - **Fix:** name how `done` is written: locally, carried by the landing target and not by the board target's pusher.

3. **MEDIUM · design** · `_lym/discussion/decision-record.md` D3 and D4
   - **Summary:** a refused target leaves the ledger, so the bar the operator reads before a machine switch shows nothing owed while the branch is still only local.
   - **Walk:** D3 says a refused target leaves the ledger (`decision-record.md:73`). D4's minutes and seconds read only the ledger (`decision-record.md:86-87`). The dobby's ahead check writes an entry only "when it starts a pusher", and `Start` starts none while a refused-push record stands (`internal/runpusher/start.go:122-125`). So the target never re-enters the ledger.
   - **Fix:** count refused targets in the field, or state the field excludes them and give it a separate refused marker.

4. **MEDIUM · design** · `_lym/discussion/decision-record.md` D9
   - **Summary:** "the first parent's ignore rules, read from the first parent's tree" names no git read that can do this, and the behaviour is unpinned.
   - **Why:** `git check-ignore` and `ls-files --exclude-standard` read `.gitignore` files from the working tree, plus `info/exclude` and `core.excludesFile`; neither takes a tree. The case in issue #242 is a project whose nested `.gitignore` the merge itself deleted. That file is gone from the work tree after the merge, so working-tree evaluation does not ignore its `bin/`.
   - **Fix:** the record must state the mechanism (for example, materialise the first parent's `.gitignore` blobs and evaluate them through an exclude-from list) and pin the observed result. The code has ignore reads only against the work tree (`internal/fabricengine/gitexclude.go:103`, `internal/websterengine/gitwrap.go:234`).

5. **LOW · design** · `_lym/discussion/decision-record.md` D9
   - **Summary:** "again on every resume past it, against the merge commit's first parent" doesn't say how a resume finds the merge commit once later commits sit on top of it, so HEAD's first parent is no longer the merge's.

6. **LOW · design** · `_lym/discussion/decision-record.md` D1
   - **Summary:** "ahead of its origin tracking ref" is undefined for a branch that has no tracking ref yet (a never-pushed pair branch), so the ahead check and the ledger have no input for that case.
   - **Evidence:** `SpawnStatusPush`'s doc notes such pushes create the upstream (`internal/fabricengine/spawn.go:117`).

**Tool calls**
- grep of `RunCommitsAhead`, the `ReadParentTips` wiring and the `MarkTaskDone` wiring: the manifest lacked the ahead read the pusher and dobby use, and the `done` write's implementation.
- grep of `SetStatusPushed` and the `ReadParentTips` callers: needed to see whether the `done` write pushes synchronously and whether the parent-tip read fetches.
- One attempted throwaway git experiment at `.scratch/gitcheck-walkthrough`: the shell guard refused it whole (a redirect into `.gitignore`), so nothing ran and no repository was created. Finding 4 rests on git's documented ignore-source behaviour and the cited code instead.
