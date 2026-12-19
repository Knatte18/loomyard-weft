---
round: 1
focus:
  - "Land pull (internal/fabricengine/pull.go): trace every remote call and every pause admission Fabric.Pull can reach, including probes, the weft replay and any handle built outside f.code, f.records and the reader. Does each go through opts.Context's gate, and does the carrying() copy reach all the places that hold a Fabric during the run (env.fabric, pullRead)?"
  - "Other users of the changed seams: check what env.sync.callContext() yields for every caller that reaches runRecordsReplay, including a nil SyncOptions.Context, and whether an ended gate wait now surfaces or is swallowed differently in any of those flows."
  - "Gone-pair reconcile (originreconcile.go, originjudge.go, battencli/readopt.go): do all of reconcileGoneRun's ls-remote calls, fetches, retries and remote-refs lock admissions use ReconcileOptions.Context, or do some build handles or admit without it? Do the comments on the field match what the code does?"
  - "Review fetch, bench archive and reconcile: the decision record asks for each path to be checked again. Verify that FetchDefaultBranch, ArchiveOwnerTips and RemoveBenchPairs send every origin call through the passed context, and that the contexts left at Background (beamcli) or at the row's context (RemoveOrphanPair, teardowns) are right for those callers."
  - "New tests (passgate_integration_test.go, leftover_integration_test.go): the change description says they were not run. Does each new row actually reach the gated network call in its fixture and assert it, rather than pass or fail for another reason? Are changed tests in the touched packages, including tagged ones, left unrun?"
  - "Change description and docs (_lym/landing/summary.md, docs/overview.md): check the held-calls claims and the Not covered list against the code, for calls listed as held that are not, and in-process pass calls still ungated that are missing from the list."
---

Seed focus for round 1. The record says only the Land pull had been checked against the code before the run, so the other three paths deserve the same tracing.
