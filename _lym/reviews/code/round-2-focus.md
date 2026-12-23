---
round: 2
focus:
  - "internal/weaverengine/resume.go#resumeAttempts, with internal/runplan/postbatch.go (PostBatchChecks), internal/runplan/fingerprint.go (RestampFingerprint) and adoptPlan: when a batch is in flight at a crash and the plan has since gained a card and edited the text of a done card, is the plan refused with nothing saved, or is the edit adopted and recorded as the baseline? Does the change description's claim about refused plans hold on every path?"
  - "internal/weaverengine/verify.go#fixCommitLines, writeSummary, beginBatch in internal/weaverengine/run.go and State in internal/weaverengine/state.go: when a verify stop is re-entered with added cards and a batch moves State.LastEnd, does the run summary still list the fix: commits and Pattern-Departure: trailers of every earlier fixer, each exactly once, also after a resumed or retried batch and a second verify stop? Do the tests show this, given what the test fixture's fakeGit.CommitLog does with its range?"
  - "internal/weaverengine/doc.go and the doc comments of keepBegunBatches, reenter and resumeAttempts in internal/weaverengine/resume.go: do they match what the code does on a verify stop re-entered with a spent fixer ladder, and on each plan it refuses, including a kept card that depends on a card outside the kept batches?"
---
