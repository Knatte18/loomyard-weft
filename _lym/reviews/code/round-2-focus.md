---
round: 2
focus:
  - "Test size and coverage together: by `git diff --numstat` over the review range, do the test lines of `internal/fabriccore` plus `internal/fabricengine` shrink as the amended decision record and its acceptance criteria require, and does every rule held by a test deleted in the range still have a holding test?"
  - "Deleted tests and trailers: for each test that exists at the review base and is removed in the range (including by commits a9fd17f9e, 3c3b94250 and 4837d7fef), is it held no looser by a test in another file, or named by a `Loosened-Check:` trailer with a measured cause?"
  - "Error identity: where a teardown's origin read fails in `internal/fabricengine/remove.go` or `internal/fabricengine/remoteteardown.go`, does the returned error still satisfy `gitexec.IsTransportFailure` for a transport failure?"
  - "Behavior against the base in `internal/fabricengine`: compare git process counts, read order, which refusal wins and deferred workspace regeneration for removal (`remove.go`), prune (`prune.go`) and the remote-warp sweep (`cleanupremotewarp.go`)."
  - "Rule placement: for the gone-pair settle in `internal/fabricengine/pendingteardown.go`, are the decisions of when it acts, what it does in what order and what it reports made in `internal/fabriccore` and covered by a tier0 test, as the task's goal asks of pending teardown?"
---
