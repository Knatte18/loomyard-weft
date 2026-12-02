## Goal

The engine's remaining rules move into fabriccore as table rows over read facts

Takes: fabric-git-reads-typed's typed reads, among them the `ls-remote` listing the seed-push outcome takes as its listed tip; the rule sites `originTargets` (originreconcile.go), `weftPathspecFilter`'s keep-or-drop choice (recordsgit.go), `namesWiredInSiblingWorktrees` (junction.go) and `scratchLinkedInSibling` (scratchlink.go), `seedPushOutcomeUnknown` and `withdrawUnansweredSeedPush` (destroy.go), `settleWeftMarker`, `reconcileWarpBinding` and `checkJunctionHealth` (reconcile.go), `siblingDirtOutsideRecords` (remove.go) and `branchStopWayForward` (originreconcile.go)
Delivers: every D5 rule as fabriccore table rows over snapshot fields, each refusal's wording and way forward as core data on the refusal, and the engine left reading the facts and running the actions; D8 and D9 bound the change
Exports: the new snapshot fields and rule functions in internal/fabriccore that fabric-reader-first and fabric-reader-rest read the facts for

## Scope

The part changes these packages:

- internal/fabriccore (about 700 changed lines)
- internal/fabricengine (about 250 changed lines)

## Decisions

### D5 — The remaining rules move into the core

Decision: These rules move from `internal/fabricengine` into `internal/fabriccore` as table rows over snapshot fields, with the engine left reading the facts and running the actions:

- origin target selection for a reconcile, from `originTargets` in `internal/fabricengine/originreconcile.go`;
- the pushed-path filter of a records commit, the keep-or-drop choice of `weftPathspecFilter` in `internal/fabricengine/recordsgit.go`, taking the tracked-path matches as read facts;
- the sibling junction census in `internal/fabricengine/junction.go` and its counterpart in `internal/fabricengine/scratchlink.go`, taking each sibling's link facts as read facts;
- the seed-push outcome in `internal/fabricengine/destroy.go`, taking the push's error class, lease answer and listed tip as read facts;
- the remaining choices made from read state in `internal/fabricengine/reconcile.go` (marker settling, warp binding, junction health), the sibling-dirty refusal in `internal/fabricengine/remove.go` and the way-forward choice in `internal/fabricengine/originreconcile.go`.

A refusal's wording and way forward are core data on the refusal, and the engine adds none.

Rationale: The entry's third idea point, and PATTERN-fabric-core's rule that rules sit only in the core.
`fabric-rules-into-core`'s review named the first four.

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

- D5: tier0 table rows in `internal/fabriccore` cover origin target selection, the pushed-path filter, the sibling junction census, the seed-push outcome, the reconcile choices, the sibling-dirty refusal and the way-forward choice; no engine file decides any of them.
- D8, D9: the packages outside fabric that import `internal/fabricengine` build and pass their tests, with only these changes outside fabric: assertions on fabric's message text, each changed to the error type or sentinel, and the `cmd/lym` guard allowlist and pinned-method list updates that a moved, deleted or added file forces.
