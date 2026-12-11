---
round: 2
focus:
  - "The prebuilt-lost line, printed by runInvocations (internal/gatecli/tierrun.go), RunAttempt (internal/gaterun/attempt.go) and possibly runTierCopies (internal/gatecli/copies.go): when one run in a call loses its binary and another fails a real test, what do verifytree.runAndRecord, detachRun.endedUnjudged (internal/gatecli/detachfixer.go), the closing line (internal/gatecli/closing.go) and a --stop-on-fail call each conclude?"
  - "Farm runs: does a lost-binary line that RunAttempt writes to its output (called from internal/farmserve/runner.go) reach the local run's log through gatecli's farm route, where the readers of that line look?"
  - "Hold and removal of stored prebuilt binaries in internal/gaterun/prebuild.go (holdStored, pruneStore, pruneUnheld, prebuildLym): can any interleaving of a reader, a prune and a republish of the same content leave a run believing it holds a binary that can be deleted, or refuse a tier although the build succeeded?"
  - "The farm's cache trim (internal/farmserve/trim.go, cacheItems and the removal of its items): does it keep a stored prebuilt binary and its hold file while a live run holds it, and does it count freed bytes only for items it removed?"
  - "The landing fixer (internal/landingshed/fixerrun.go): after a charged turn that commits and then times out, dies or halts without reaching the gate check, which head range does the spent halt name on resume?"
  - "Tests: does a test fail if prebuildLym stops holding the binary on its fresh-build or reuse path, or if either runner stops printing the lost-binary line?"
---

The entries cover the areas where a fix is expected to add new text that no reviewer has read.
