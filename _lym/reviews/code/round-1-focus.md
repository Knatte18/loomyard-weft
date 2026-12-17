---
round: 1
focus:
  - "Amendment scope: review only what changed since the settle, namely commit 510bd5f26 (internal/cleanupcli), commit d0aa245a4 (internal/tendercli/cli_test.go) and the conflict resolution of merge a669bcb94 (read through git show --remerge-diff). Leave the settled remainder and the parent's own changes alone."
  - "internal/tendercli/cli_test.go, d0aa245a4: compare the deleted stopped_integration_test.go (as added in _lym/reviews/code/settle-record.patch) with its folded form in TestPauseAndResume_WriteLiftAndRefuseOverTheHub. Is every assertion and precondition kept, and can the hub state, strand environment variable, process-wide gate or in-process creel daemon shared with the earlier steps change what either part proves?"
  - "internal/tendercli/cli_test.go: do the host test's name, its doc comment and the file header still describe what the file and the test now check, under the repository's comment conventions?"
  - "internal/cleanupcli, 510bd5f26: with both verb tests and TestPrimeSegments now passing sweepNoTemp, what still checks the temp segment and the wiring of Command() to sweepUserTemp? Weigh this against the two Loosened-Check trailers and whether they name every check that got weaker."
  - "internal/cleanupcli, 510bd5f26: the change lies outside the decision record's subject. Is it a justified departure that the commit message states adequately, and does it treat the root cause of the test failure it describes (a directory owned by a subordinate id left in the shared temp root)?"
  - "Merge a669bcb94: in docs/research/README.md and docs/research/area-trial-sandboxes-round-3.md, does the resolved outcome text keep both sides' statements accurately and agree between the two files?"
---

Seeded from a comparison of the current diff with the settled patch.
The files that differ are the four in internal/cleanupcli and the tendercli test files; the merge had conflicts in the two research documents.
