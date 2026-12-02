## Goal

One runner registry per fabriccore action kind, with the ownership token store and the destructive runners in destroy.go, used by the first verbs

Takes: the reader's handles; fabriccore's `ActionKind` constants in action.go and the per-verb runner maps, of which `ActionRefDelete` alone has ten verb-owned runners
Delivers: D3's registry: one runner per action kind taking the reader's handles, each action carrying every input its runner needs as fields fabriccore sets, a difference between two verbs' runners of one kind set as an action field by the core, and a runner's produced facts written to the snapshot fields the core declares for its kind; the engine-private ownership token store beside `Mutations`, keyed by creation, which an inverse action names for destroy.go's gate; every destructive runner, a hard reset included, in destroy.go through its gate; each runner recording the mutation entries today's code records for the same effect. The verbs fabric-reader-first moved pass the registry to `runRule` and lose their runner maps and steps structs; `runRule` keeps its parameter for the rest; D8 and D9 bound the change
Exports: the registry and the action input and produced-fact fields in internal/fabriccore that fabric-runners-rest completes

## Scope

The part changes these packages:

- internal/fabricengine (about 1150 changed lines)
- internal/fabriccore (about 300 changed lines)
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

- D3: the destruction gate's table-driven tier1 test refuses each of containment, ownership, dirtiness and force through the exported verbs that destroy.
- D8, D9: the packages outside fabric that import `internal/fabricengine` build and pass their tests, with only these changes outside fabric: assertions on fabric's message text, each changed to the error type or sentinel, and the `cmd/lym` guard allowlist and pinned-method list updates that a moved, deleted or added file forces.
