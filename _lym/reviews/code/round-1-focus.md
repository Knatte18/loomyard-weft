---
round: 1
focus:
  - "In TestSmokeTentedGitReachesTheHostThroughTheShim and TestSmokeTentedMergeTaskRunsItsStepsOnTheHost (internal/creelcli/smoke_broker_gitshim_test.go, smoke_broker_hostruns_test.go): does every strand whose brokered or gated host call must end on the host's answer get the wider cap, including the `code-fix` strand `other`? Does any daemon-socket wait or join named in the record's Seen section stay bounded by the 5 s cap?"
  - "In the same two tests: does any subtest rely on a call reaching the cap (a still-running answer, a detached or repeated join, a timeout assertion) for a role that now has 30 s, so that it no longer checks what its name and comments say, or runs much longer?"
  - "Across the other broker smoke tests in internal/creelcli: does any other tented host operation that must end on the host's answer still run under the 5 s cap, and does the record's scope (git-shim and merge tests) cover it?"
  - "internal/creelcli/smoke_broker_test.go and smoke_broker_hostruns_test.go: do the comments on the cap constants, `brokerCallWindow`, `loadedCapFor` and `brokerWriterRole` still describe the code now that two caps exist, and do they follow the repository's comment conventions?"
  - "`brokerCallWindow` now derives from `brokerLoadedCap` for every tented call: what does this change for the tests that keep the 5 s cap, given the record's requirement not to slow the broker tests that wait out the cap?"
  - "Commit 2a354a808: do the Root-Cause and Loosened-Check trailers match the diff and the record, including the quoted figures (201 ms median, 45 s to 120 s) and every check the diff loosens?"
---

Seeded from the decision record and the single commit in `5873bc568..HEAD`; the run has no plan, so the per-card check does not apply.
The record's decision to add no test that reproduces the load is settled by the parent.
