---
round: 2
focus:
  - "In internal/gitrepo/firstparentreads.go, do FirstParentPathCommits and FirstParentMessagesContaining parse the same SHAs and messages whatever the user's git config says, log.showSignature on signed commits included? Does a test in internal/gitrepo fail if that protection is removed, reading a repository whose commits are in fact signed?"
  - "Does the new bullet in pattern/PATTERN-gitrepo-client-boundary.md about local reads agree with every local read that runs git, such as IsAncestor, CommitsNotIn, NewPathsIn, ConflictedFiles and MergeHeadPresent, and with the paragraph the diff adds to internal/gitrepo/doc.go?"
  - "In internal/fabricengine/committedfile_integration_test.go, does TestAnchoredFileFirstParentHistory fail if AnchoredFileFirstParentHistory returns uncommitted working-copy bytes?"
  - "In internal/loomcli/recordhistory_test.go, does each row of TestRecordHistoryCut fail when recordHistoryFrom returns a wrong history, with the expected value independent of the code under test?"
  - "In _lym/landing/summary.md, does each speed claim carry before and after figures from the current code on one set-up, and does the blast radius cover every consumer of AnchoredFileFirstParentHistory, the weaver state history in internal/weavercli/wiring.go included?"
  - "The range changes writeSessionTranscript in internal/shuttleengine/claudeengine/sessionname_test.go to unset the Claude config directory variable. Does the task's amended board entry license this change, or does the change description account for it?"
---
