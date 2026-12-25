---
round: 1
focus:
  - "internal/gatecli/farmroute.go handOver, rerunOnPeer and placeRun, with farmchoice.go decideRoute and faultedMachine: does every retry loop end, does the hub's machine stay excluded wherever commit 2952f3fa8 excludes it, and do local-capable and farm-first calls behave as before except where the record asks for a change?"
  - "Farm build mismatch and listener drain (issue 540): for each placement path, does a call now reach another eligible host within the same call and name it in the report, and does a draining listener let the runs it accepted finish, as the record asks?"
  - "internal/gatecli/farmattempt.go toolchainCrash with the added panic marker and compilerPanic pattern, and farmfault.go judgeRepeatedCrash: can a fault of the code under test be classed as a host fault or the reverse, is each tier's crash retried on another host before any fixer runs, and what happens when no second farm machine can take the rerun?"
  - "internal/gatecli/farmfault.go needsPeer and holdsNoTierTest, with farmroute.go farmBar: does a run that asks for no peer really have no command to run anywhere, including guard and vet steps, builds-first runs and unread test sets, and does every placement message name the guard or vet step?"
  - "internal/gatecli/fixerchanges.go and detachfixer.go: is the list of files a fixer changed right for committed, uncommitted, reverted, renamed, deleted and untracked files and after formatting, and is it reported on every exit path after a fixer, the earlier-run one included?"
  - "internal/gateslot/baseline.go SleepSlack (issue 548): does the wider slack cover the spread the record reports without loosening the check for other baselines or other callers of SleepSlack more than the record asks, and do tests and docs that quote the old figure still hold?"
  - "File length guard in the card and batch keys (issue 542): does the guard run for a card that adds or edits a production file, committed or not, and do its marker, watch pattern and the PATTERN texts agree?"
  - "Do the added tests in internal/gatecli exercise the changed paths, the rerun on another peer, the drain wait and the repeated crash among them, and are they economical and in the right tier?"
---

The focus follows the six faults of the decision record.
The retry and crash-classing paths carry the most new control flow.
