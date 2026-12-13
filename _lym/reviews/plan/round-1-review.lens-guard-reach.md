```yaml
lens: guard-reach
outcome: reported
```

## guard-reach: whether each guard the cards add can be reached

**Per guard, reachable or not**
- Card 2, `RealGit` "no git outside the shim root" error: reachable when PATH holds only shim directories.
- Card 2, a resolver error failing the spawn: reachable.
- Card 3, `OwnRefusal` (no pair branch found, or several): reachable from a slugged worktree whose pair branch is absent or ambiguous.
- Card 3, the prime guard in `ReadHostGitFacts`: unreachable by design. It is a declared fail-loud wiring guard, since the handler reads no facts for a worktree with no slug. Not a finding.
- Card 3, "nothing to commit" (tree equals `OwnTip`'s and no `AllowEmpty`): reachable.
- Card 3, `ErrRefMoved` after the facts are read: reachable by a race. The test row rewrites HEAD between the facts and the run.
- Card 3, `embeddedRepositories` and `IndexGitlinks` under the pathspecs: reachable for paths, `-A`, `-u` and `commit -a`.
  - A pathspec naming a path inside a nested repository (`sub/f`) escapes both reads.
  - Probed on git 2.53.0: an outer `git add sub/f` over an untracked nested repository staged nothing and ran no clean filter. Over a tracked gitlink it failed with `fatal: Pathspec 'sub/f' is in submodule 'sub'` (exit 128) and ran no filter; `add -u -- sub/f` did the same.
  - So the guarded site does not recur unguarded. Not a finding.
- Card 4, `RuleGitRequest` shape checks: reachable only through a hand-made `Client.Git` request, as the card says.
- Card 4, `RuleGitRequest` for a target `TargetIsCommit` denies: reachable only through a hand-made request. The input the card names cannot occur. See F2.
- Card 4, `RuleGitPathspec` for a pathspec opening `:`: reachable only through a hand-made request, since the shim refuses `:` first.
- Card 4, `RuleGitPathspec` for a pathspec leaving the root: reachable through the shim, e.g. `git add ../x` from the root. Card 6 keeps the leading `..`.
- Card 4, `RuleGitPrime`: reachable only for an orchestrator caller. For every other strand in the prime, `newCallerScope`'s `RuleCaller` refusal comes first. See F1.
- Card 4, `RuleGitOwnBranch`: reachable.
- Card 4, `RuleGitEmbedded`: reachable.
- Card 4, `RuleGitHead` on a commit or ref-moving reset: reachable.
- Card 4, `RuleGitHead` on a reset that moves no ref while HEAD is a symbolic ref to another branch: reachable. The target is `OwnTip`, which is not `HeadCommit`.
- Card 4, `RuleGitInProgress`: reachable for a merge, cherry-pick or revert, where HEAD stays symbolic. Its rebase way forward is shadowed. See F3.
- Card 4, `RuleGitSoft`: reachable (a `--soft` reset that moves no ref during a merge, or with an unmerged entry).
- Card 4, `RuleGitFloor` (no floor, or below the floor): reachable.
- Card 4, `RuleGitHistory`: reachable.
- Card 5, `checkGitRequest` before any git fact is read: reachable, and it runs after placement as the card says.
- Card 5, `OpenHostGit`'s refusal of a missing or unapproved policy: reachable. It is ordered ahead of `Decide`'s own caller refusals. See F4.
- Card 5, `Client.Git` answer with no `Git` body: unreachable but for a handler bug. It is a declared fail-loud guard. Not a finding.
- Card 5, `afterAcceptWayForward` for the git verb: reachable when the connection drops or passes the cap after the write.
- Card 5, retry of an old daemon: reachable. An old daemon answers `broker-git` through `resolve` and then `creelengine/server.go:603`, `unknownVerbText`, which `Client.Broker` retries.
- Card 6, refusal of a global option or location variable on a forwarded subcommand: reachable.
- Card 6, refusal of a `Toplevel` that is not the worktree: reachable through `-C` or a symlink into another checkout.
- Card 6, the hook's `add`: reachable. Card 7 sets `GIT_DIR` and `GIT_INDEX_FILE` exactly as card 6 matches them.
- Card 6, the hook's `add` from outside the worktree: reachable when a hook changes directory.
- Card 6, the table's other refusals (`--amend`, a commit with no message, `add -f`, `reset --merge`, the write forms): reachable.
- Card 7, an empty message after cleanup: reachable.
- Card 7, a hook that fails: reachable.
- Card 7, a dial or broker failure: reachable.
- Card 7, exit 127 when the exec fails: reachable.
- Card 8, `EnsureGitShimDir` failure: reachable when the state directory cannot be written.
- Card 8, the in-tent branch filling `GitShimRoot`: reachable for a code run of a lym the agent built or ran with `go run`.
- Card 9, the code-run PATH strip: reachable through `codeRunConfinement`. Its only callers are `hubgeom/coderun.go:20` and `gatecli/tenting.go:46`, both through `CodeRunConfinement`, so the strip does not recur unguarded.

**Findings**

F1 — MEDIUM — class consistency — `_lym/plan/04-strandbroker-git-rules.md` (`RuleGitPrime`, `TestDecide` prime rows)
- **Summary:** D6's prime refusal and its way forward (the operator from a host shell) are reached only by an orchestrator caller.
  - Every other strand in the prime has a name with no slug, so `newCallerScope` refuses it first with `RuleCaller`.
  - That refusal's way forward is "ask from the orchestrator or from a strand of a task worktree", which is wrong for git, since the prime's orchestrator is refused too.
  - The card's prime rows ("a commit, a stage and a `reset --hard` with no commit in the prime") name no caller. A non-orchestrator caller would pin `RuleCaller` and never reach `RuleGitPrime`.
- **Evidence:** `internal/strandbroker/decide.go` (`newCallerScope`: `if !orch && name.Slug == ""` refuses with `RuleCaller` before `Decide`'s verb switch); `internal/agentname/agentname.go:81` ("Slug is empty in the prime and in a standalone run").
- **Fix:** for `VerbGit`, answer `RuleGitPrime` with its host-shell way forward for every caller placed in the prime, before or in place of the slug check. Build the prime rows with both an orchestrator caller and another prime strand.

F2 — LOW — class consistency — `_lym/plan/04-strandbroker-git-rules.md` (`RuleGitRequest` for a target that is not a commit)
- **Summary:** the input the card names, "a commit the tent's object store holds and the code store does not", cannot occur.
  - A linked worktree shares the code store's `objects`.
  - The shim resolves `Rev` with real git in the code store, and it refuses `GIT_OBJECT_DIRECTORY` on a forwarded subcommand.
  - The refusal is reached only by a hand-made `Client.Git` request with an id the store lacks.
- **Evidence:** `internal/tenting/agentpolicy/grants.yaml` (`git-objects` grant on `${git_common_dir}/objects`); card 6's location-variable refusal; card 7's `rev-parse --verify <rev>^{commit}` in the tent.
- **Fix:** name the hand-made request as the reaching input.

F3 — LOW — class consistency — `_lym/plan/04-strandbroker-git-rules.md` (`RuleGitInProgress`, rebase case)
- **Summary:** the rebase way forward ("its end by the operator from a host shell") cannot be reached for a commit or a ref-moving reset during a rebase.
  - git detaches HEAD for a rebase, and the card lists `RuleGitHead` ahead of `RuleGitInProgress`, so the caller gets `git switch <own>` mid-rebase instead.
- **Evidence:** the order of the rule list in card 4's Intent; D6's in-progress rule in `_lym/discussion/decision-record.md`.
- **Fix:** test the in-progress state before the HEAD rule, or have `RuleGitHead` defer to the rebase message when `InProgress` names `rebase-merge` or `rebase-apply`.

F4 — LOW — class design — `_lym/plan/05-broker-git-verb.md` (`Serve` and `gitFacts` order)
- **Summary:** `gitFacts` opens a `HostGit` before `Decide` places the caller in a scope.
  - It makes a stage directory, runs a tenter check start and reads git facts.
  - So a missing or unapproved host-git policy answers ahead of `Decide`'s own refusals of the caller (`RuleCaller` for an unparsable name), and a caller `Decide` would refuse still opens the host git.
- **Evidence:** `internal/strandbroker/handler.go` (`Serve` calls `Decide` last; `newCallerScope` runs only inside `Decide`); card 5's "then it calls `gitFacts` before `Decide`"; dependency card 7's `OpenHostGit` (stage directory and `CheckLine`).
- **Fix:** run `newCallerScope`'s placement and the prime check, through a pure pre-check `Decide` exposes, before `gitFacts` opens anything.

Throwaway repository created and removed: `.scratch/gitcheck-guard-reach`.

**Tool calls**
1. A git probe of `add` on a path inside a nested repository. The guard refused it for an `rm` on a computed path, so nothing ran. It was needed to judge whether the pathspec-inside-repository case escapes the embedded checks, which no file in my context shows.
2. The same git probe, rerun without the refused part: git's real behaviour for `add sub/f` and `add -u -- sub/f` with a clean filter.
3. `rm` of the throwaway repository, plus greps for the `CodeRunConfinement` callers and `agentname`'s slug and orchestrator rules. This checked whether the code-run PATH guard recurs and whether `RuleGitPrime` is reachable; neither was in my context.
4. A grep for `unknown verb` and a read of the daemon's `resolve`. This checked the old-daemon retry path for the new verb, since only the client side of that text was in my context.
5. A grep for unknown-verb text across `creelengine`, to find where the daemon emits it.
6. A read of the daemon's default verb case (`server.go:603`), which confirmed the text an old daemon answers.
