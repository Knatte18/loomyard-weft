---
round: 1
focus:
  - "internal/gatecli/*.go non-test (run.go, closing.go, guardscan.go, scope.go, detachrun.go, detachfront.go, farm.go, cli.go): the extractions (callFailures, callExit, gateLoadRefusal, dropUnconcernedWatched, farmStatusOf, closing rules) must keep the pre-change behaviour; compare each moved body against its old form for changed branches, exit codes and refusal wording."
  - "internal/shuttleengine/await.go and its test: the record names no change outside internal/gatecli; settle whether this change is licensed by the answer key and whether it alters production behaviour."
  - "Behaviours the deleted per-case tests pinned (scopes, test_integration, detachfront, strayfiles, farmrun): settle whether data-loss, corrupted-state or previously-broke guards are still reached by a flow step or a tier-0 row, and whether the commit messages or change description claim otherwise."
  - "Shared-hub flows (scopes, test_integration, detachfront, farmrun, pair, redfirst): look for state leaking between steps (hub reset incomplete, listener or release-file left over), steps whose order hides a failure, and assertions that no longer check what the test name states."
  - "Shortened timeouts, leases and grace bounds in tests and in detachrun.go/farm.go (0.7 s to 3 s, 200 ms and 50 ms waits): settle whether any production default changed, and whether a test bound could now admit the failure its name rules out."
  - "Loosened checks: assertions, tolerances or limits widened or removed in tests that exist at the review base, including cmd/lym/filelength_test.go ratchet entries; check for Loosened-Check trailers and for a removed assertion no other test still holds."
  - "Tier-0 rows added (run_test.go, scope_test.go, only_test.go, trx_test.go, farm_test.go, farmroute_test.go, tierrun_test.go): settle whether any expected value is computed by the code under test instead of a literal."
  - "Answer-key scope: the decision record asks for the farm*_test.go cut after farm-language-seam lands and for a change description with before and after medians, test counts and an unreached-behaviour list; settle whether the diff and summary.md carry each, and whether any figure quoted there is backed by measured runs."
  - "Repository rules: file-length ratchet entries, comment conventions on new or changed doc comments, and tooling names (LoomYard, lym, board, Sketch, decision record) appearing in repository docs or comments the diff adds."
---

Seed focus for round 1. Entries name where to look; none pre-states a verdict.
