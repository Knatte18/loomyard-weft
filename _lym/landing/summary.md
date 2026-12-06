# loomcli: move verb decisions into loomcore, share one hub per flow

Each flow test of `internal/loomcli` built its own wired hub, and each tier2 smoke test built a hub and a tmux server.
This change moves the verbs' decisions out of the code that reads the hub and tests them as tier0 table rows.
The flow tests that remain share one wired hub per flow.

## What changes

New package `internal/loomcore` holds decisions as functions from plain facts to a result.
It imports only the standard library, runs no git or process and touches no file.
Its decisions:

- `MemberPairNames` and `ReceiverWorktrees`: which worktrees a decision on a project record reaches.
- `OldestHeldRecords`: which commit a push of a run's records stops at.
- `NewestReplacedRecordCommit`: which commit replaced a record.
- `PeerRecipe` and `ProducerRow`: peer recipe choice and the producer's row.
- `StoredRecordStartRefusal`: whether a stored record may start a run.
- `DisagreeingSeedRefusal`: the refusal wording for a seed that disagrees with the recorded parent.

`internal/loomcli`, `internal/landingshed` and `internal/runpusher` now read the facts and call these decisions or their own pure functions:

- `landingshed`: `leadFacts.mayLead`, `decideLead`, `chainFacts.leaderFate`, `chainFacts.memberFate`, `stepAfterBisection`, `markRecords` and `decideQueueAction` choose the finalize queue's steps.
  `HeadAheadWording` words the refusal of a merge whose task head is not an ancestor of the parent's upstream tip.
- `runpusher`: `decideParentPush`, `parentOwnedRefusal`, `ownerBlocker`, `dropLanding` and `settleLandingOwedElsewhere` hold what `pushParent` and the settle step decided inline.
  `pushParent` reads the facts into `pushCandidate` values and acts on the result.

The decisions keep their previous behaviour; the refusal and way-forward texts are unchanged.

The tests move with them:

- The finalize queue flows split into a batch, a bisect and a landing flow, each over one shared hub.
- The local landing, ahead-await, parked goto, landing seam, parent push, landing deps and pre-bootstrap tests share a hub per flow instead of building one per case.
- The provider-free tier2 scenarios run as parallel subtests.
- The refused resume with no live driver needs no pane and runs at tier1.
- Tier0 rows now cover the decisions above, so the live tests assert what only a live rig shows.

`docs/overview.md` and `pattern/PATTERN-leaf-packages.md` list `internal/loomcore`.

## Design decisions

- The decisions take plain facts and return a result, so the verb keeps all the reading and acting.
  A fact a decision does not yet need holds its zero value, which never counts as a reason to act (`leadFacts`, `outcomeFacts`).
- Behaviour the old tests pinned stays covered at the cheapest tier that can show it.
  A live assertion moved to rows only where a pure decision now owns the behaviour; "Check by hand" lists the ones loosened.

## Check by hand

- **No before and after times are given, so this change makes no claim that the tests got faster.**
  The aim was tier1 at 15 s and tier2 at 30 s for `./internal/loomcli`, from a range of 25–59 s and 77–130 s.
  Run `lym gate test --wait --no-carry --host local --tier <n> ./internal/loomcli -- -count=1 -v` twice each for tier1 and tier2, on the base and on this branch, and compare against those targets.
  The targets may not be met.
- **Loosened checks.**
  These live assertions are now pinned by rows or by a smaller live step:
  - `TestFinalizeQueue_LandsABatch`: a fast-forward conflicting with the leader builds no chain is no longer asserted over a live hub.
  - `TestFinalizeQueue_BisectsAFailedBatch`: the budget-only bisection prefix and the two memory-pressure stops are no longer driven over a live hub.
  - `TestLocalLanding_FlowOverOneHub`: the landing key's `PushNow` flag is asserted after a later landing, when an earlier landing already set it.
  - The disagreeing-seed refusal wording and the dropped-landing refusal wording are no longer asserted live in full; the `internal/loomcore` rows and `decideParentPush` rows pin the text, and `TestLoomVerbsOverABadReedPair` and `TestParentPush_PlainRunsOnThePrime` pin the way forward.
  - `TestLoomResumeReconcilesThenRefusesWithoutLiveDriver` now reads reed's state file as absent instead of asking a live tmux server for the session.
- **Finalize queue flows.**
  Check `internal/loomcli/finalize_queue_*_test.go` for any loosened check above that you do not accept as pinned elsewhere.

## Merge danger

The change rewrites control flow in `internal/landingshed` (finalize queue and parent merge), `internal/runpusher` (parent push) and `internal/loomcli`, and adds `internal/loomcore`.
It changes no record or board format, deletes no data and pushes nothing, so a revert of the landing commit restores the old code.

**Door:** two-way
**Blast radius:** loom
