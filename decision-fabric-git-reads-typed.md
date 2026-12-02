## Goal

Engine git-output parsers move into internal/gitrepo typed reads, with one ahead-and-behind count per pair

Takes: the engine's parsers of porcelain status, `worktree list`, `ls-remote` heads and tags, `ls-tree`, `diff-tree`, numstat, `ls-files -z`, `check-ignore -z`, `branch --format` and log output, in `destroy.go`, `pushclassified.go`, `remoteleftover.go`, `worktreelist.go`, `linechange.go`, `dirtiness.go` and about 25 other engine files; the broad tests as the behaviour guard
Delivers: D4's parser step: each parse becomes an `internal/gitrepo` typed read, or goes where an in-process read replaces it, and its engine callers call that read; destroy.go's parsed reads move the same way while its destructive git calls stay; a read moved into gitrepo removes only a temporary directory it made through `internal/lymtemp`; a moved parser takes no engine test with it, and gains a gitrepo test only where no gitrepo test reaches it. D4's ahead-and-behind step: one `rev-list --left-right --count A...B` typed read, which replaces the engine's paired `IsAncestor`, `CommitsNotIn`, `HasUnpushed` and `HasUnpulled` reads of one pair; those methods stay for callers outside fabric. Each new read that runs git joins `gitrepoPinnedRunBoundMethods`. D8 and D9 bound the change: git commands may change, what each verb leaves and the exported API stay
Exports: the typed reads in internal/gitrepo, the ahead-and-behind read among them, that fabric-reader-first and fabric-runners-first call

## Scope

The part changes these packages:

- internal/gitrepo (about 1100 changed lines)
- internal/fabricengine (about 550 changed lines)
- cmd/lym (about 50 changed lines)

## Decisions

### D4 — The engine runs git only through the git client packages

Decision: The engine's reader and runners run git only through typed methods of `internal/gitrepo` and read `.git` only through `internal/dotgit`.

- No engine file parses git's output.
  Only two engine files run git through `gitexec`:
  `internal/fabricengine/destroy.go` its destructive git calls, and `internal/fabricengine/housekeeping.go` its `gc` and config writes.
  Every read whose output either file parses today, such as `destroy.go`'s porcelain status and NUL-separated path lists,
  moves to an `internal/gitrepo` typed read like the parsers below.
- No destructive or `gc` method is added to `internal/gitrepo`,
  and the runner registry reaches a `gitrepo` handle's `ResetHard` only from `destroy.go`,
  so `cmd/lym/destructiveguard_test.go` still sees every destructive primitive.
- The engine still reads `gitexec`'s error types and predicates, such as transport failure, to map an error to its outcome class and to read the facts D5's rules take.
- The engine's parsers of porcelain status, worktree list, `ls-remote`, `ls-tree`, `diff-tree` and numstat output move into `internal/gitrepo` as typed reads, or go where an in-process read replaces them.
  A read moved into `internal/gitrepo` removes only a temporary directory it created itself through `internal/lymtemp`,
  such as `WorktreeTreeID`'s index directory.
- `gitrepo.New` is called only in the reader.
  The reader also serves the handles a verb's lock callbacks hold, such as the origin judge's remote-refs hold,
  and any further handle a read opens on a checkout, such as the second handle pull's owed-tips read opens on the code checkout.
  The runner registry takes the reader's handles, so one run opens each repository once per process.
- `internal/gitrepo` gains the ahead and behind count of D2 as one typed read.
  `HasUnpushed`, `HasUnpulled`, `IsAncestor` and `CommitsNotIn` stay for callers outside fabric.
- Fetch, pull and push keep the remote-refs lock through `internal/gitrepo`, as PATTERN-gitrepo-client-boundary states.

Rationale: A thin adapter holds no git plumbing of its own, and typed reads in one client package are shared by every verb.
This departs from the entry's list, which names the git output parsers among the rules to move into the core.
A parser of git's text is I/O adaptation, not a rule: kept in the core, it would teach `internal/fabriccore` git's output formats,
while `internal/gitrepo` already parses git's output for every caller.
`git rev-list --left-right --count A...B` prints the count of commits only in A, a tab, then the count only in B,
so B is an ancestor of A exactly when the second count is 0.
This was observed on git 2.53.0, the hub's version, in a throwaway repository:
with `main` two commits past a fork and `up` one, `main...up` printed `2	1`, and `main...main~1` printed `1	0`.
The output form is git-rev-list(1)'s `--left-right` and `--count` options.

### D8 — The git behaviour that may change, and what stays

Decision: The engine's git commands, their order and their count may change.
What a verb leaves stays as it was:

- the refs, worktrees, tags, junctions and files a successful verb leaves;
- which refusals a verb makes and when, by class, each refusal still naming its way forward;
- the error types and sentinels callers outside fabric test with `errors.Is` or `errors.As`;
- the locks a verb takes, the remote-refs lock included;
- the mutation record's entries, kind for kind;
- the archive tag before every teardown of a records branch, the push order of PATTERN-pair-remote, and the housekeeping of PATTERN-fabric-boundary.

An error's message wording may change.
A test outside fabric that asserts fabric's message text changes to assert the error type or sentinel instead.

Rationale: The operator lifted the restructure's ban on changing git behaviour so that runs get cheaper.
This bounds the lift to how git is driven, never what it leaves or which guard holds.

### D9 — The exported API stays

Decision: The names and signatures of `internal/fabricengine`'s exported verbs, handles and types that packages outside fabric call stay source-compatible in this task.
`internal/fabriccli` changes only where an engine change forces it to.
The rule binds this task alone; `fabric-branch-and-handle` changes the run listing's read signatures after it.

Rationale: About 270 test files across about 55 packages import the engine.
Holding the surface keeps this task inside fabric and lets D7's broad tests run unchanged on both sides of D1.

## Constraints

- PATTERN-fabric-core: the core runs no git and does no I/O, and the engine takes the verb's locks, guards destructive actions, keeps the mutation record and alone maps an error to its class.
  D3, D4 and D5 keep all of it.
- PATTERN-fabric-boundary: only `internal/fabricengine` runs git on the code and records sides, destruction only in `internal/fabricengine/destroy.go`, and housekeeping only in `internal/fabricengine/housekeeping.go`.
  D4 keeps both files' git calls where they are.
- PATTERN-gitrepo-client-boundary: go-git reads go through `readGoGit`, and fetch and push take the remote-refs lock.
  D2's in-process reads use `internal/gitrepo`'s go-git reads; its config-key read is new.
- PATTERN-leaf-packages: `internal/dotgit` imports only the standard library, and `internal/fabriccore` only the standard library and `internal/fabriclayout`.
- PATTERN-test-speed: every test opens with `tiergate.Require`, and D7's tests are tier1 because they spawn git.
- PATTERN-code-conventions: a package's `doc.go` documents only that package, which D6 holds for the engine.
- `internal/dotgit` refuses a repository whose ref storage is not `files`, and its callers then ask git.
  Every in-process ref read of D2's reader, through `internal/dotgit` or go-git, keeps that fallback:
  a repository whose `extensions.refStorage` is not `files` is read through git.
- Each new `internal/gitrepo` read that runs git joins `gitrepoPinnedRunBoundMethods` in `cmd/lym/gitrepoboundary_test.go`.
- `TestEngineTests_StayWithinTheBuilderCallCap` holds the engine's builder calls at 2,001, its cap, at `0e4f21e36`.
  A card that adds D7's tests removes narrow tests in the same card, so the cap holds at every card.

## Auto-mode assumptions

- The line target counts `internal/fabriccli` with the other three packages, since it was part of fabric before the restructure.
- Every decision Q1 to Q8 of the support log's question ledger settles is a self-made pick: D1, D4, D7, D8, D9 and D10.

## Open risks

## Acceptance criteria

- D4: a tier1 test of `internal/gitrepo` pins the ahead and behind read: counts on both sides of a fork, and a second count of 0 when B is an ancestor of A.
- D8, D9: the packages outside fabric that import `internal/fabricengine` build and pass their tests, with only these changes outside fabric: assertions on fabric's message text, each changed to the error type or sentinel, and the `cmd/lym` guard allowlist and pinned-method list updates that a moved, deleted or added file forces.
