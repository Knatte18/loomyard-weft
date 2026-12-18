---
round: 1
focus:
  - "internal/pairteardown/skip.go, teardown.go, removal.go: does a paused run, or one whose agent is idle at a question, now count as quiet for `fabric remove`, and does it still wait when the driver is genuinely active?"
  - "internal/battencli/cancel.go and cli.go: does `batten cancel --remove` end the run's processes itself and leave the remote teardown to the background without waiting on it, and is the background hand-off safe if the caller exits?"
  - "internal/fabricengine/remoteteardown.go, remove.go, taskbranchdiscard.go and internal/fabriccore/removal.go, teardownjob.go: does the non-waiting teardown still finish its work (no skipped cleanup, no leaked state), and is the root cause of the hang addressed rather than only timed out?"
  - "Tests in cancel_test.go, removethrough_test.go and awaitrunlock_integration_test.go: do they still check what they say, and do they exercise the paused and idle-at-question paths that changed?"
  - "Comment and doc accuracy: internal/pairteardown/doc.go and new comments against the changed behavior, and commit messages against the diff."
---

Seeded from the decision record's Goal section, which is the only populated section. The focus covers the two halves of the idea (quiet-detection for `fabric remove`, and non-waiting teardown in `batten cancel`), the tests, and the documentation.
