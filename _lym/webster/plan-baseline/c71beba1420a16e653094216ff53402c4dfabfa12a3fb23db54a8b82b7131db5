---
format: 5
approved: true
language: go
---

# Plan: fabric core — remove, destroy, cleanup, prune, remote teardown and pending teardown move to the core

Part 3 of the fabric core move.
The rules of remove, cleanup, the remote-warp sweep, prune, the archive, the owner archive, the remote leftover probes, the remote teardown, the pending teardown and the teardown lock move into `internal/fabriccore` as pure functions over a snapshot.
`internal/fabricengine` reads each verb's snapshot in today's phases, runs the action list through `runRule` and keeps every lock and `destroy.go` guard at execution.
The teardown child becomes a verb of its own over its own snapshot read under the teardown lock, and pushes every archive tag before any delete on origin.
The public teardown verbs keep their signatures, errors, printed text and mutations, and the concern's tests shrink: each card names the tests it deletes with what holds each, and the rule each kept test alone guards.

## Card Index

1 — teardown-job-core — move the teardown job type and the wording of failed remote steps and pending records into the core
2 — teardown-child-rule — make the teardown child's remote steps a core rule over its own snapshot, tag pushes before any origin delete
3 — remove-rule — move Remove's refusals, action list and job verdicts into the core
4 — cleanup-rule — move Cleanup's primary-branch rule, classification and per-orphan rule into the core
5 — cleanup-remote-warp-rule — move the remote-warp sweep's kept reasons and per-candidate rule into the core
6 — prune-rule — move Prune's passes and verdicts into the core
7 — owner-archive-rule — move the owner archive's rules into the core and move the archive-parent rows to pairteardown
8 — remote-leftover-rule — move Add's leftover judgements into the core
9 — teardown-lock-rule — move the detached push's skip order and the teardown lock refusal into the core

## Shared Decisions

### Decision: action kinds and outcome classes

- **Decision:** the closed action set gains `ActionTagPush`, an archive tag push whose runner keeps `gitrepo.PushWithRetryReasons`' loop inside the one action (D3).
  An origin delete's runner is today's gated delete, unchanged, and keeps its result for the core to copy, so no outcome class is added.
  When an action list ends on a failed action, the engine returns that runner's own error, so the sentinels callers match (`ErrPairBusy`, `ErrArchiveFailed`) survive the move; `ErrStrayPathKept` survives as the engine's own return after the hand-off, as card 3 keeps it.
  A lock a verb takes by one try per slug is taken by the engine, and its answer reaches the rule as a fact: held, busy, or the lock error's text.
  A remote half that belongs to a later part's concern, the discard's origin steps, is one seam-call action whose runner is today's code (D9).
- **Applies to:** cards 2–5

### Decision: guards and locks stay where they are

- **Decision:** every destructive action runs through `destroy.go`'s executors with today's ownership and dirtiness declarations; slug validation stays `validateWorktreeSlug`'s; the teardown lock, the weft write lock and the remote-refs lock are taken where they are today (D4).
  No rule moves into `destroy.go`, and `destroy.go`'s tests stay as they stand.
- **Applies to:** all cards

### Decision: what holds the acceptance criteria outside these cards

- **Decision:** the origin move refused when the pair went live after the snapshot is held by part 2's `TestReconcileOrigin_Moves` live-pair row, since the live-pair probe runs just before that move (D4).
  The test outside fabric that removes a hubforge pair with no seam of its own is `internal/pairteardown_test#TestRemoveOrphanPair`, tier1: it builds a pair through `hubforge.AddPair`, installs no seam, and removes it unrefused through `fabricengine`'s `Remove` (D5, D13).
  The teardown verbs use no required seam, so this part adds none to the installer, and the teardown child's entry point in `internal/fabriccli/teardownchild.go` takes the seams `cmd/lym/main.go` installs at start.
  The criterion of a verb's printed `mutations` array is held by each verb's assertion of its exact `Mutations` entries, since the CLI envelope prints that record unchanged (`internal/fabricengine/doc.go`, "The mutation record"), and by the CLI assertion card 2 adds for the gone-pair settle.
  The archive-parent test moves to `internal/pairteardown` and not to `internal/shedengine`, which the record's Scope estimates a change in: the rows pin fabric's archive of a parent merge, which only the hand-over that `pairteardown` drives reaches, and the moved rows take their takeover from the state `pairteardown`'s own fixture plants, so no shed code changes.
- **Applies to:** all cards

### Decision: the change description

- **Decision:** the commit of each card lists the tests it deleted with what holds each, and for each kept or moved test the rule it alone guards, as its Intent states them (the added entry "The restructure cuts fabric's test code").
- **Applies to:** all cards
