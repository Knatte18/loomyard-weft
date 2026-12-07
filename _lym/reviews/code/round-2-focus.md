---
round: 2
focus:
  - "internal/loomcli/pusher.go and internal/loomcli/pusher_test.go: does a test fail if the pusher verb stops using the pre-push check that runs under a run pause?"
  - "internal/runpusher/run.go (settleLevelEntry) and internal/runpusher/run_test.go: does a test fail if a level pass stops clearing Declined, CheckStop or LastFailure?"
  - "internal/runpusher/run.go (markOwed, recordDeclined, recordAttempt, noteDeclined): when is each of Declined, CheckStop and LastFailure written and cleared, under which lock, and does the push summary then say correctly whether a branch is retried?"
  - "internal/runpusher/run.go (Run, workRemains) and internal/loomcli/prepush.go (guard, skipsCheck): does every exit that leaves commits unpushed give its reason, and do the notice, the recorded reason and the comments match what happened to the run's pause?"
  - "internal/shellguard/amend.go: which ordinary spellings of an amending commit, global git flags with a value word included, does the pattern deny or let through?"
  - "_lym/landing/summary.md, internal/tendercli/cli.go (resume help) and internal/tenderengine/doc.go: do the Merge danger lines, the claims about the recorded reason and the account of what a lift starts match the diff?"
---
