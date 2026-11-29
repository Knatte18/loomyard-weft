---
format: 5
approved: true
language: go
---

# Plan: fabric core — merge-in, mid-merge, handover, takeover, integrate, task patch and discard move to the core

Part 4 of the fabric core move.
The rules of merge, its guards, lifecycle, record, staging, paths and errors, mid-merge, the hand-over, the takeover read and write, the weft integration, the task patch and the task-branch discard move into `internal/fabriccore` as pure functions over facts or a snapshot.
`internal/fabricengine` keeps every read, lock, `destroy.go` guard, error type and mutation record.
The merge verbs, `TakeOverRun`, `HandOverTips` and `DiscardTaskBranch` run as core rules through `runRule`.
The takeover and status reads cut their `internal/shedengine` and `internal/shedrun` imports.
`OriginParentRunStatus` and `OriginBattenStatus` return the bytes, the record's place and found, and their callers decode through shed (the added entry "Origin record readers return the tree path so the printed parse error stays").
The takeover reads and results carry fabric's own `fabriclayout.TakeoverEntry`, filled by the codec's takeover decoder.
The takeover write stays a `state.WriteJSON` patch of the one takeover key.
A shed-module test written before the cut pins the status file's bytes, and another pins the JSON-key parity of the two takeover types; the takeover tests that rest on shed's records move to the shed module (D12).
The concern's tests shrink: each card names the tests it deletes with what holds each, and the rule each kept or moved test alone guards.

## Card Index

1 — takeover-status-bytes-test — pin the takeover write's status file bytes in the shed module, before the cut
2 — takeover-entry-seam — add fabric's takeover entry, the takeover decoder and the status lock seam, with their adapters
3 — takeover-stop-rule — move the judgement of a takeover met by a rejected records push into the core
4 — takeover-shed-cut — cut fabric's shed imports from the takeover and status reads and move their shed tests to the shed module
5 — takeover-write-rule — run TakeOverRun and the takeover entry's landing as core rules with an action list
6 — handover-rule — run HandOverTips as a core rule with an action list
7 — integrate-rule — move the weft integration's replay decisions and conflict text into the core
8 — task-patch-discard-rules — move the patch skip list and the merge-in-only test into the core, and run DiscardTaskBranch as core rules
9 — merge-rules — move the merge reasons, record, freshness, sync, conclude checks and path mapping into the core
10 — merge-in-rule — run MergeIn, MergeInAt and Merge as core rules with an action list
11 — merge-lifecycle-rule — run the continue, abort and staging verbs as core rules and move the mid-merge answers

## Shared Decisions

### Decision: action kinds, verdicts and errors

- **Decision:** the closed action set gains the kinds cards 5, 6, 10 and 11 name; each kind's comment names the action fields it reads.
  A verb registers its own runner for a kind it shares with another verb, as part 3's verbs do for `ActionTag` and `ActionRefDelete`.
  A verb's rule decides its action list, and a verdict function decides what the verb returns, which the engine maps to today's typed errors and result fields.
  When an action list ends on a failed action, the engine returns that runner's own error, so the errors callers match (`*ErrMergeIncomplete`, `*ErrMergeInRequired`, `*MergeGuardError`, `ErrArchiveFailed`, `ErrPairPushRunning`) survive the move.
  The mapping from `gitrepo` and `gitexec` errors to outcome classes stays `outcomeClassOf` (D3).
- **Applies to:** cards 3, 5, 6, 8, 10, 11

### Decision: stepped reads

- **Decision:** a rule that decides over several git answers names the one read it needs next, and the engine reads only that.
  So every verb reads in today's order and starts no more git processes on any path than today (D2).
- **Applies to:** cards 3, 5, 6, 8, 9, 10, 11

### Decision: guards, locks and shared helpers stay

- **Decision:** every destructive action runs through `destroy.go`'s executors with today's declarations, and the weft write lock, the teardown lock and the push lock are taken where they are today (D4).
  `trailerValue`, `lastTransitionCommit`, `anchorJoin`, `moveUnderAnchor` and `isZeroBlob` stay in the engine, since files of other concerns call them (D9).
- **Applies to:** all cards

### Decision: where the record's scope estimate and this plan differ

- **Decision:** the callers that change outside fabric are `internal/adoptcli`, `internal/pairteardown` and `internal/loomcli`, the readers of the cut status and takeover types.
  `internal/battencli` and `internal/landingshed` call only verbs whose signatures, errors and results this part keeps (`DiscardTaskBranch`, `ReadHandOverMark`, `Merge`, `MidMerge`, `MergeGuardError`, `ErrMergeInRequired`), so no card changes them.
  `internal/testkit/fabrickit` gains no setter, since the core tests build the new facts as struct literals.
  `plantRunTransition` and `statusJSON` belong to the code-tip and replay concerns of later parts and stay.
- **Applies to:** cards 4, 9, 10, 11

### Decision: which flows run through `runRule`, and their seam tests

- **Decision:** the merge verbs, the merge lifecycle verbs, `TakeOverRun`, `HandOverTips` and `DiscardTaskBranch` run as core rules through `runRule`.
  The last three follow the parent's added entry "TakeOverRun, HandOverTips and DiscardTaskBranch carry D3 as core rules".
  Each flow has a tier0 flow table pinning its refusals, verdicts, phase requests and action order:
  `TestMergeFlows`, `TestMergeLifecycleFlows`, `TestTakeOverFlows`, `TestHandOverFlows` and `TestDiscardFlows`.
  Each also has one tier1 seam test that asserts its phases' snapshot on a real hub and the end state:
  `TestMerge_Snapshot`, `TestMergeLifecycle_Snapshot`, `TestTakeOverRun`, `TestHandOverTips` and `TestDiscardTaskBranch`.
  A step whose lock the engine holds for that step alone today, the takeover entry's push lock, runs as one action whose runner drives a rule of its own through `runRule`, so the lock is held where it is today (D4).
  The weft integration, which is no verb, keeps the engine's step order and asks plain-fact core rules at each decision, as part 3's smaller rules do (the leftover judgements, the teardown lock).
  Each of its steps reads what the rule names next, so every decision sits in the core and no read is added (D2, D3); its kept tier1 test, `TestIntegrateWeft`, asserts the end state.
- **Applies to:** cards 5, 6, 7, 8, 10, 11

### Decision: the printed mutations criterion

- **Decision:** the verbs whose result carries a mutation record assert their exact `Mutations` entries in one kept or new test: `Merge`, `MergeIn` and `MergeInAt` in card 10, the lifecycle verbs in card 11, `DiscardTaskBranch` in card 8.
  `TakeOverRun` and `HandOverTips` return `fabriclayout.TakeOverResult` and `HandOverResult`, which carry no mutation record, so they print none; `integrateWeft` is no verb, and its caller's records belong to the anchor change (D4, D5).
- **Applies to:** cards 5, 6, 7, 8, 10, 11

### Decision: the change description

- **Decision:** each card's commit lists the tests it deleted with what holds each.
  For each test it kept or moved, the commit names the rule that test alone guards, as its Intent states them (the added entry "The restructure cuts fabric's test code").
- **Applies to:** all cards
