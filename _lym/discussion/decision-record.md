## Goal

One snapshot reader keyed on fabriccore's fields, used by add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile

Takes: `runRule`'s `snapshotRead` parameter in executor.go and the per-verb read methods of the steps and run structs; fabric-git-reads-typed's typed reads; fabric-core-last-rules' fact fields
Delivers: D2's reader: one read function per fabriccore snapshot field, each field read once a phase and again only when an answer's `Reread` names it, read again under a later phase's lock; ref, `HEAD`, upstream, branch and worktree list reads in-process through `internal/dotgit` and gitrepo's go-git reads, falling back to git when `extensions.refStorage` is not `files`; a new gitrepo typed read of the repository-local `remote.*` and `branch.*` keys through go-git's `Repository.Config`, and one of `git rev-parse --git-path hooks`; `gitrepo.New` called in the reader for the verbs it serves, the reader holding the handles their lock callbacks use. The verbs add, clone, checkout, detach, cleanup and its remote warp, prune, remove and remote teardown, takeover, task-branch discard, reconcile and origin reconcile pass the reader to `runRule` and lose their own read closures; D8 and D9 bound the change
Exports: the reader type, its field registry and its handle accessors in internal/fabricengine, which fabric-reader-rest extends and the runner registry takes

## Scope

The part changes these packages:

- internal/fabricengine (about 1150 changed lines)
- internal/gitrepo (about 200 changed lines)
- cmd/lym (about 20 changed lines)

## Decisions

### D2 — One snapshot reader per verb run

Decision: `internal/fabricengine` reads a verb's snapshot through one shared reader, keyed on the core's snapshot fields.

- Each field has one read function in the reader, and no verb supplies its own read closure.
- Within one phase, a field is read once.
  A field asked in a later phase, after a lock was taken, is read again under that lock.
  Within a phase it is read again only when an answer's `Reread` names it.
- The phases stay as PATTERN-fabric-core states them: early refusals before any lock, the rest under the verb's lock, origin only when the rule asks.
- Ref, `HEAD`, upstream, branch and worktree list reads run in-process, through `internal/dotgit` and `internal/gitrepo`'s go-git reads.
- Config reads run in-process only for the repository-local keys fabric writes itself, `remote.*` and `branch.*`.
  go-git's `Repository.Config` reads the repository's own `.git/config` alone,
  while `Repository.ConfigScoped` merges the global and system layers (go-git v5.19.1, `repository.go`).
- The hooks path stays a git read, through a new `internal/gitrepo` typed read running `git rev-parse --git-path hooks`,
  since `core.hooksPath` may come from global or system config.
- A field whose read fetches fetches its side at most once per phase,
  and again only when an answer's `Reread` names it, whatever the cause: a rejected push, or a wait in a core backoff loop such as the origin judge's.
  A fetch of one tip by SHA or ref, as remote teardown makes once per branch, is a separate typed read that this bound does not cover.
- Ahead and behind of two commits, and with it ancestry, is one `git rev-list --left-right --count A...B` per pair (D4).
- The working tree's status stays one `git status` per side and phase it is asked in.
- An exported engine read that no verb runs through `runRule`, such as the run listing's reads, uses the same reader, built for the call.
- A detached child reads its own snapshot under its own lock, as today.

Rationale: The entry's first idea point.
Each verb today keeps its own reader over the old helpers, and pull resolves the same upstream several times and spawns several ancestry and count reads where one count per pair answers them.
Reading again under each new lock keeps the lock's protection against another process's change between phases.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - moved-verbs-private-handles-outside-reader (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D2: D7's lock interleaving test of a verb whose rule asks a field before and under its lock refuses or acts on the value another process wrote between the two phases.
- D8, D9: the packages outside fabric that import `internal/fabricengine` build and pass their tests, with only these changes outside fabric: assertions on fabric's message text, each changed to the error type or sentinel, and the `cmd/lym` guard allowlist and pinned-method list updates that a moved, deleted or added file forces.
