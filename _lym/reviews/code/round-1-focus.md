---
round: 1
focus:
  - "contracts/stencils/weaver/weaver-template-batch.md (new cold-fixer paragraph) against internal/gatecli/doc.go `# Card fixer`, the help in internal/gatecli/cli.go and the fixer setting's validation: which gate calls can actually hand off to a fixer (card, batch), and do the three texts agree with the code on it?"
  - "Same paragraph and the new help line: check each other claim about fixer behaviour against internal/gatecli/cardfixer.go and the runner (who and which call shapes hand off, when it commits, the commit subject, the formatting commit, which edits stay uncommitted and how that call then exits, the `## Cold fixer reply` section), and whether an implementer following the paragraph does the right thing in each case."
  - "internal/gatecli/cli.go long help: flag sentences were dropped to fit the size cap. Is every dropped fact still stated in the help the user sees, the manual-tier and `--upto` behaviour included?"
  - "internal/gatecli/farmattempt.go `toolchainFrames` and `toolchainCrash`: does the added frame prefix match the traces a real `go vet` fault produces, including a fault on a goroutine whose own trace may hold only analysis-pass or go/types frames; can code under test produce a matching frame; and do the new cases in farmattempt_test.go resemble a real vet trace and test binary trace?"
  - "internal/gatecli/report.go `transfer_seconds` and `sent_dependencies`: does every farm tier run that sent something reach a `tier_runs` row (crashed, repeated, no-verdict and cancelled runs included), and do the help, doc.go and field comments describe when each value is present and what it measures as the code that records it does?"
---
The diff is small and covers the three faults in the record's Goal, one commit each plus a format commit. The record's Scope, Decisions and Acceptance criteria are empty, so the Goal's "To do" lines are what the change is measured against.
