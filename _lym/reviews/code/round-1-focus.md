---
round: 1
focus:
  - "internal/gatecli/farmroute.go runFarm, rerunOnPeer, handOver, plus farmfallback.go: trace a finalize call under auto and farm-first through each way the farm can be lost (before placement, lease ran nothing, lost mid-run, rerun faulted too, peer refusing on build mismatch, drain or release wait). Does every path end with a run here within the bound, and does any still halt as a farm fault that the fallback should settle?"
  - "The bound on peer waits: do all waits of one finalize call, including reruns, listener or release waits and request time against an unreachable peer, count toward farmcore.FarmFirstWait in all? Is the shared waitedForPeers pointer safe if runs of one call can be placed or rerun concurrently?"
  - "Barred cases: under beam.gate_host farm, --host farm and a kept-off language row, can any changed branch now run here? Check the new noLocalCandidate and finalizePrefersFarm conditions, and how failed peers, localOnly ends, skipped tests and budget reruns behave for a finalize call now that it is no longer farm-pinned."
  - "rerunOnPeer and rerunAfterFarm with held slots: check lease release on every return, the slot wait and placement records, a failed local acquire, and whether verdict, farm skips, crash judgement and after-state from the earlier farm attempt survive the second local rerun."
  - "The one-line output the record asks for: does every fallback path print that the farm was gone, how long the call waited and that the run goes here, and is that text true in each case where goneCause applies, including non-finalize farm-first calls and a peer that is up but has no free slot?"
  - "The landing side, which the diff does not touch: read the finalize gate caller and commits 2952f3fa8 and 6f9bb4e7f. Do the lock and retry now apply only to faults the fallback does not settle, and does a farm fault still give no verdict and blame no run of a landing batch?"
  - "Stale statements of the old rule: search the whole repository, including Go doc comments, docs/ and stencils, for text still saying a finalize call waits for or never leaves the farm. Check the changed doc sentences against the code, including the beam.gate_host comment and template line."
  - "Tests: do farmchoice_test.go and farmroute_integration_linux_test.go exercise the mid-run loss with no peer left, farm-first as well as auto, the shared bound across tier runs, and the halting cases under a farm host? Do renamed cases still check what their names say?"
---

Seed for round 1. The diff is one commit that replaces the finalize call's farm pin with a farm-first placement and a local fallback. The risk sits in the rerun paths and in the bound shared across runs.
