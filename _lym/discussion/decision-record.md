## Goal

Every verb runs through the runner registry; runRule takes no runner map, and the engine runs git only through gitrepo outside destroy.go and housekeeping.go

Takes: fabric-runners-first's registry and action fields
Delivers: the rest of D3: the remaining verbs run through the registry, action kinds that run one git effect merge in fabriccore, `runRule` drops its runner map, and every steps struct, runner map, `keepingLastError` and `keepingFirstError` goes. D4's remaining steps: only destroy.go and housekeeping.go run git through `gitexec`, only destroy.go calls `ResetHard`, `gitrepo.New` is called only in the reader, the registry takes the reader's handles so a run opens each repository once a process, and gitrepo gains no destructive or `gc` method; D8 and D9 bound the change
Exports: nothing new; the engine's shape that fabric-engine-comment-cut documents

## Scope

The part changes these packages:

- internal/fabricengine (about 1000 changed lines)
- internal/fabriccore (about 150 changed lines)
- cmd/lym (about 30 changed lines)

## Decisions

### D3 — One shared runner per action kind

Decision: One registry in `internal/fabricengine` holds one runner per `fabriccore` action kind, and `runRule` takes no runner map from its caller.

- An action carries every input its runner needs: paths, refs and flags.
  A runner reads no verb's steps struct, and the per-verb steps structs, runner maps, `keepingLastError` and `keepingFirstError` go.
- Where two verbs' runners of one kind differ today, the core sets the difference as a field of the action.
- Action kinds that run the same git effect merge into one kind in `internal/fabriccore`.
- A runner's produced facts, such as a new head, go into the snapshot fields the core declares for that action kind, beside its outcome.
  The rule, the inverse action and the verb's result read them there.
- The executor keeps each creation's ownership token in an engine-private store beside the mutation record, keyed by the creation.
  An inverse action names the creation whose token its runner presents to `internal/fabricengine/destroy.go`'s gate.
  The store is new: `Mutations` in `internal/fabricengine/mutation.go` holds no token today.
- Every runner of a destructive kind, a hard reset included, lives in `internal/fabricengine/destroy.go`
  and runs through its gate, which checks containment, ownership, dirtiness and force as today.
- Each runner records in the mutation record the entries today's code records for the same effect, kind for kind.

Rationale: The entry's second idea point: the action list becomes the only git sequence.
Today several verbs each run the same action kind with their own runner.
The guard, token store and mutation record bullets hold PATTERN-fabric-boundary's destruction chokepoint, unchanged.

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

- D3: Review: `runRule` takes no runner map; one registry holds one runner per action kind; no per-verb steps struct or runner map remains in `internal/fabricengine`.
- D3, D8: D7's broad tests pass on D1's before side and on the landed tree, asserting the refs, worktrees, tags, junctions, files and mutation record entries each verb leaves, and each refusal's class.
- D4: Review: no file of `internal/fabricengine` parses git output, and only `internal/fabricengine/destroy.go` and `internal/fabricengine/housekeeping.go` run git through `gitexec`; no file of `internal/fabricengine` but `destroy.go` calls `ResetHard` on a `gitrepo` handle, whatever the receiver's name; `gitrepo.New` is called only in the reader; `internal/gitrepo` gains no destructive or `gc` method.
- D8, D9: the packages outside fabric that import `internal/fabricengine` build and pass their tests, with only these changes outside fabric: assertions on fabric's message text, each changed to the error type or sentinel, and the `cmd/lym` guard allowlist and pinned-method list updates that a moved, deleted or added file forces.
