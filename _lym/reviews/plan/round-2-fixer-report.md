---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
---

## Changes

- **F16** (`_lym/plan/06-replay-classification.md`), fixed as proposed.
  - Step 5: `StoreRecords` reads nothing after the pick, since `replayWeft` reads nothing after `cherryPickOnto`.
    `StoreBolt` asks `FieldReplayBaseline` for every replay, with or without a by-entry step.
    The `FieldReplayEnd` reader records `KindCommitsDropped` before it reads the end tip, so a failed end read still records it.
  - Step 6: past the pick, a failed action, a failed baseline read or a failed end read lists `ActionReplayRestore`.
    The reader keeps the failed read's error in `ReplayFacts` and returns nil, so `runRule` does not end the flow.
    The verdict returns that error, with a refused restore joined into it.
  - The paragraph after `runReplay` now records only `KindRepoAdvanced` once a Bolt flow ends done, and points to step 5 for `KindCommitsDropped`.
  - `TestReplayFlow` rows added: a Bolt replay with no by-entry step asks the baseline; a weft replay asks nothing after the pick; a failed baseline read and a failed end read each list the restore; the end tip is asked last only for a Bolt replay.
- **F17** (`_lym/plan/07-pull-verdicts.md`), fixed as proposed.
  - Step 3: the marker is read only when no move record stands.
    Either early stop asks `FieldWeftBranch` and ends the flow with no `FieldWeftFetch`.
    Only with neither stop does the rule ask `FieldWeftFetch`, and its upstream anchor stop does the same.
  - `TestPullFlow` row added: a move-record stop and an empty-marker stop each ask the branch and never the fetch.
- **F18** (`_lym/plan/11-reconcile-verdicts.md`), fixed as proposed.
  - Step 6: the first `FieldSweepJunctions` read holds only the junction health and the wired names.
    After the wire and the scratch link have run, whatever their outcome, a second read gets the desired names and the on-disk names.
    The removals and the skip note come from that second read.
    The card says why the order matters: `fslink.CreateDirLink` creates the anchored directory as the link's parent.
  - The `TestReconcileSweepFlow` row now pins the on-disk read after the wire and the scratch link.
- Self-check fixes (`_lym/plan/06-replay-classification.md`):
  - The **The flow.** facts sentence now says `ReplayFacts` keeps the error of a failed baseline or end read.
  - The `ReplayResult` list now names that read's error beside the stopping action's class.

## Self-check

- fix-consistency, LOW: the `ReplayVerdict` paragraph named no read error after step 6 changed. Fixed as proposed.
- fix-consistency, LOW: the facts sentence did not say a failed baseline or end read's error is kept. Fixed as proposed.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
