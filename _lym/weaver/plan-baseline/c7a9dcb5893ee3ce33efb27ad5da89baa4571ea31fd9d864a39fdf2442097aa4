---
format: 5
approved: true
language: go
---

# Plan: Fold the board branch's history daily from the prime dobby, verified and pushed leased

The prime dobby squashes Bolt's board branch once a day behind the default-off `fabric.bolt_squash` switch.
It folds every commit older than seven days into one baseline, then one commit per day.
It rebuilds the chain by fast-import with every tree reused, checks the rebuild against the chain it read, and pushes it leased on that tip.
Every Bolt then realigns through the landed realign verdict and expires the reflog entries of the old history.
The cards run bottom-up: the identity read, the pure rule, the git writes, the realign's expiry, the fabric verb, the event kind, the dobby job, its wiring, then PATTERN and the board note.

## Card Index

1 — chain-committer-identity — read the committer's name and email in the first-parent chain
2 — squash-fold-rule — the pure fold rule, the rebuild check and the verb's rule in fabriccore
3 — history-rewrite-writes — gitrepo's fast-import chain writer and reflog expiry
4 — realign-reflog-expiry — housekeeping expires a realigned Bolt's old reflog entries
5 — bolt-squash-verb — the fabric squash verb in boltsquash.go and its two-layout flow test
6 — squash-event-kind — the hubevents kind of a squash attempt
7 — dobby-daily-squash — the prime dobby's daily job, its state and its event lines
8 — squash-switch-wiring — the fabric.bolt_squash key and the beamcli wiring of the job
9 — pattern-docs-note — the PATTERN changes and D9's board note

## Shared Decisions

- D2 has the folded prefix rebuilt from the same inputs each time, so it keeps its commit ids.
  The cards meet that by keeping the leading folded commits as they are and writing from the last of them: a rebuild from the same inputs would give the same ids, and keeping them skips writing them again.
- The dobby reads ownership through the existing `Deps.Owner`, which `internal/beamcli/dobbydeps.go` already wires with `boardengine.OwnedElsewhere` and which answers the root's owner on the prime's dobby, and the hub's pause through `Deps.PauseCovers("")`.
  The new seam carries only the switch read and the verb.
- `internal/beamcli/dobbydeps.go` is on the file-length ratchet, so card 8 joins the new assignment to the existing prime-only assignment line and adds no line.
- The verb runs off the tick on a goroutine, as the build cache trim does, so its network steps hold no tick; the binary check waits for it.
- The squash event kind joins neither importance list, so the actor rules judge it.
- The verb's outcomes are decided by `fabriccore.BoltSquashRule` and tested as its tier0 rows; the engine only reads the rule's fields and runs its three new action kinds and the existing board pull (PATTERN-fabric-core).
- The flow test reaches the verb's divergence abort, its check abort and its lease refusal through unexported hooks on each `Bolt`, set from `export_test.go`, so no package-level state is shared between tests.
- The verb takes its caller's `SyncOptions`, and the dobby's wiring passes `EnvSyncOptions()`, so the skip-git and skip-push switches hold the squash as they hold every other dobby Bolt sync.
- A failed rebuild check and a non-lease refusal end in an error naming a way forward, since the hourly retry meets them again until the operator acts.
  A baseline skew names its own way forward: it holds until a commit newer than the skewed one ages past the cutoff.
- No card writes a hub's config: `fabric.bolt_squash` ships off, and the operator or the hub orch turns it on from the prime worktree (D4).
- `PATTERN-fabric-boundary`'s overview line takes the declared text whole; the fabric membership, import and knows-nothing rules the old line carried stay in its background file's `## Fabric isolation` section, enforced by `TestFabricProduction_ImportsNothingAboveFabric` and `TestFabricTests_ImportNothingAboveFabric`.
- Plan tier0 budget: card 2 adds under 0.1 seconds and card 7 about 0.3 seconds, together well within 60 seconds.

## PATTERN changes

- `PATTERN-fabric-boundary` — changes: Running git on warp or weft: only `internal/fabricengine`, in-process; destroying only in its `destroy.go`, hub writes via a hub `os.Root`, store gc, repack, reflog and archive-tag expiry only in `housekeeping.go`, the board branch's history rewrite only in `boltsquash.go`.
- `PATTERN-bolt-squash` — adds: Rewriting Bolt's board branch: only fabric's daily squash, where the root is not owned elsewhere and the squash switch is on; trees kept and checked, pushed leased on the tip it read; a Bolt realigns onto a rewrite only from its last-held tip's twin or a folded day. (test)
