# Card 5 — strandbroker-git-rules

**Create:**
- `plan:internal/strandbroker#VerbGit` -> `const VerbGit = "git"`
- `plan:internal/strandbroker#GitRequest` -> `type GitRequest struct`
- `plan:internal/strandbroker#GitAnswer` -> `type GitAnswer struct`
- `plan:internal/strandbroker#RuleGitRequest` -> `const RuleGitRequest Rule = "git-request"`
- `plan:internal/strandbroker#RuleGitPrime` -> `const RuleGitPrime Rule = "git-prime"`
- `plan:internal/strandbroker#RuleGitOwnBranch` -> `const RuleGitOwnBranch Rule = "git-own-branch"`
- `plan:internal/strandbroker#RuleGitHead` -> `const RuleGitHead Rule = "git-head"`
- `plan:internal/strandbroker#RuleGitInProgress` -> `const RuleGitInProgress Rule = "git-in-progress"`
- `plan:internal/strandbroker#RuleGitEmbedded` -> `const RuleGitEmbedded Rule = "git-embedded"`
- `plan:internal/strandbroker#RuleGitPathspec` -> `const RuleGitPathspec Rule = "git-pathspec"`
- `plan:internal/strandbroker#RuleGitFloor` -> `const RuleGitFloor Rule = "git-floor"`
- `plan:internal/strandbroker#RuleGitHistory` -> `const RuleGitHistory Rule = "git-history"`
- `plan:internal/strandbroker#RuleGitSoft` -> `const RuleGitSoft Rule = "git-soft"`
- `plan:internal/strandbroker#checkBrokerPeer` -> `func checkBrokerPeer(facts Facts) error`
- `plan:internal/strandbroker#gitCallerScope` -> `func gitCallerScope(caller Record, facts Facts) (callerScope, error)`
- `plan:internal/strandbroker#callerScope.decideGit` -> `func (s callerScope) decideGit(req Request) (Action, error)`
- `plan:internal/strandbroker#checkGitRequest` -> `func checkGitRequest(req Request) error`

**Edit:**
- `internal/strandbroker#Request`
- `internal/strandbroker#Answer`
- `internal/strandbroker#Facts`
- `internal/strandbroker#Action`
- `internal/strandbroker#Decide`
- `internal/strandbroker_test#TestDecide`
- `internal/strandbroker/doc.go`
- `PATTERN.md`
- `pattern/PATTERN-strand-broker.md`
- `docs/overview.md`

**Uses:**
- `internal/strandbroker_test#baseFacts`
- `internal/strandbroker#Refusal`
- `internal/fabricengine#HostGitFacts`

**After:**
- `4-fabricengine-host-git-request`

**Intent:**
D5's typed git request and D6's rules, decided by `Decide` from facts the handler gathers, with no I/O (`decide.go` stays pure).
The new rule code goes in a new file `internal/strandbroker/decidegit.go`.

**The request.** `GitRequest` is the wire body of the git verb: `Op string` (`stage`, `commit` or `reset`), `Pathspecs []string`, `All` and `Update bool`, `Message string`, `AllowEmpty bool`, `Mode string` (`soft`, `mixed` or `hard`) and `Target string`, each with an `omitempty` JSON tag.
It carries no argv, environment, config, directory or file name (D5).
`Request` gains `Git *GitRequest` (`json:"git,omitempty"`), and `Answer` gains `Git *GitAnswer` (`json:"git,omitempty"`), which holds `ExitCode int`, `Stdout` and `Stderr string`.
`Facts` gains `Git fabricengine.HostGitFacts`, which only a git verb fills, and `Action` gains `Git *GitRequest`.

**The rules.** `Decide` takes `VerbGit`, scopes its caller with `gitCallerScope` in place of `newCallerScope`, and then calls `decideGit`; its unknown-verb way forward names git beside the four.
`gitCallerScope` is pure, and the handler also calls it before it opens anything (card 6).
It runs `checkBrokerPeer`, which holds `Decide`'s platform and program-sender refusals, moved there unchanged; then refuses `RuleGitPrime` for a caller whose worktree has no slug; then answers `newCallerScope`.
`decideGit` acts only in the caller's own worktree, the one its identity record names (D6), and refuses, each refusal naming its rule and way forward:
- `checkGitRequest`, pure and run first, both by `decideGit` and by the handler before it reads any fact (card 6), refuses the request's shape:
  `RuleGitRequest` for no `Git` body, an `Op` outside the three, a field the op does not take (pathspecs, `All` or `Update` on a commit or reset, a message on a stage or reset, a mode or target on a stage or commit), `All` with `Update`, a mode outside the three, or a target that is not a full lowercase hex commit id; way forward: run the command through the shim, which sends the request lym takes.
  The shim sends only well-formed requests, so the input that reaches it is a hand-made request through `Client.Git`.
  `RuleGitPathspec` for a stage pathspec that opens `:` (git's magic, which the host's `add` would apply, and which no fact read can follow) or that is not `filepath.IsLocal` once cleaned, such as one the shim rewrote from `..` out of the root; way forward: name a path plainly, inside the worktree.
  So no host read ever walks or stages a path the request names outside the worktree.
- `RuleGitPrime`: any operation by a caller placed in the prime, the worktree with no slug, orchestrator or not, stages and resets that move no ref included; way forward: the operator works from a host shell (D6).
  `gitCallerScope` answers it ahead of `newCallerScope`'s slug check, which would tell a prime strand that is no orchestrator to ask from elsewhere.
- `RuleGitOwnBranch`: `Facts.Git.OwnRefusal` set, its text and the host shell.
- `RuleGitEmbedded`: a stage whose `Embedded` facts are non-empty, naming them; way forward: stage the other paths by name (D6, D7's Bound).
- `RuleGitInProgress`: a commit or a ref-moving reset while `InProgress` is non-empty, tested ahead of `RuleGitHead`, since a rebase detaches HEAD.
  While `InProgress` names `rebase-merge` or `rebase-apply`, the way forward is only the operator ending the rebase from a host shell.
  Otherwise a merge names `lym fabric merge --continue` or `lym fabric merge --abort` (the merge task's writer's steps),
  and a merge, cherry-pick or revert also names `git reset --hard` with no commit, which moves no ref, is admitted in the tent, and removes `MERGE_HEAD`, `CHERRY_PICK_HEAD` and `REVERT_HEAD` with the work tree's changes (D7).
- `RuleGitHead`: a commit or a ref-moving reset while `HeadRef` is not the own branch (detached or another branch), way forward `git switch <own>`;
  and a reset that moves no ref while `HeadRef` is set and `TargetIsHead` is false, since git would move that branch, way forward `git switch <own>` or `git checkout --detach` first.
- `RuleGitSoft`: a `--soft` reset while `MergeInProgress` or `Unmerged`; way forward `lym fabric merge --continue` or `--abort`, or a `--mixed` or `--hard` reset.
- `RuleGitRequest` again for a reset target that `TargetIsCommit` denies; the inputs that reach it carry an id the code store lacks: a hand-made request through `Client.Git`, or a shim call whose environment adds an object directory the host does not read, such as `GIT_ALTERNATE_OBJECT_DIRECTORIES`, since the shim resolves its target in that environment; way forward: name a commit of the code store, as `git log` lists it.
- `RuleGitFloor`: a ref-moving reset with no `Floor`, or whose target does not hold it; way forward: the operator's reset from a host shell.
- `RuleGitHistory`: a ref-moving reset whose target is neither `TargetOnOwn` nor `TargetInTrustedReflog`; way forward: reset to a commit of the own branch's history.
A reset is ref-moving when the target is neither `TargetIsOwnTip` nor `TargetIsHead` (D6).
Stages and resets that move no ref skip the HEAD, in-progress and floor rules, but for the HEAD rule above and the soft rule.
An admitted request answers `Action{Verb: VerbGit, Worktree: own, Starter, Owner, Git}`.
These rules decide what reaches the code store's branch from a tent, so the attack-surface bound is the rule list: the caller's own branch alone, forward by a commit, back only to an own commit at or above the floor.

**Docs and pattern.** `doc.go`'s Requests section names the git verb among the closed set and its caller text, the message and the pathspecs, checked against facts read on the host.
`docs/overview.md`'s package-tree line for `internal/strandbroker/`, which names the four requests, gains the git request and its rules.
`PATTERN-strand-broker` changes as the decision record's `## PATTERN changes` declares; `PATTERN.md`'s entry line becomes:

```
- `PATTERN-strand-broker` — No request carries a key, a command line, an argv or an environment, or caller text bar what its kind states: fabric-merge's step and merge-stage's paths, and the git request's commit message and pathspecs, checked against facts read on the host. None starts an orchestrator. (test) — [background](pattern/PATTERN-strand-broker.md)
```

`pattern/PATTERN-strand-broker.md`'s opening paragraph and closed-request-set rule, as `tent-git-host-runs` leaves them, are brought to the entry's text: the broker answers the git request beside `start`, `list`, `end` and `relaunch`, placed the same way, acting only in the caller's own worktree, and its caller text is the message and the pathspecs.

**Tests.** `TestDecide`, tier0, gains rows built with `baseFacts` and a hand-made `Facts.Git`:
a commit on the own branch admitted with its request in the action;
refusals for a detached HEAD, another branch, a merge in progress (naming `lym fabric merge --continue`), a stage reaching an embedded repository, a stage reaching a gitlink, a pathspec outside the worktree, a reset below the floor, a reset to a commit outside the branch's history and trusted reflog, a reset with no floor, a reset that moves no ref while HEAD is a symbolic ref to another commit, a `--soft` reset during a merge, and a commit, a stage and a `reset --hard` with no commit by an orchestrator in the prime, each `git-prime`;
a commit by a prime strand that is no orchestrator, also refused `git-prime`;
a commit during a rebase, with HEAD detached, refused `git-in-progress` naming the host shell;
a stage, a `reset --hard` to the head and a `reset --hard` to the detached HEAD's own commit admitted on a detached HEAD;
a `reset --soft` to an own unpushed ancestor admitted;
a reset to a commit in the trusted reflog and off the branch admitted;
a request with a message on a stage refused `git-request`;
a stage pathspec `:(glob)**` refused `git-pathspec`.
They add about 0.1 seconds to a tier0 run.
The criterion's stage rows over a real nested repository are card 4's: its test shows each stage form's facts name the repository with no filter run, and the embedded rows here refuse those facts.

**ImpactSummary:** Four structs gain an omitempty field each that no current request or answer sets, and `Decide` gains a verb the four existing verbs never reach; the existing rows decide as before.

**Commit:** 5: Decide the broker's git request by D6's rules
