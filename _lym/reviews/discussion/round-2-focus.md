---
round: 2
exclude_lenses: []
focus:
  - "Measurement (D7, the Constraints cost table, the process-count acceptance bullet): does the named command report the cost of the run's own before and after calls for the four shuttle packages, at the tier the figures are labelled with, without being carried from an earlier green run, and is that pinned by a recorded command and output? Check what `lym gate report` and `lym gate test --help` actually give."
  - "Process counting (D5 acceptance): do the before and after counts cover the same set of processes, given that hook commands run through production code such as `exec.CommandContext` in pluginhook.go are not started by the test through execkit?"
  - "Fake engine rig (D4 and its Review bullet): can every present and absent capability branch still be reached, given that crashresume.go, accountrelaunch.go and interruptguard.go detect capabilities by Go type assertion, and can a reviewer apply the ban on fake types in test files as written?"
  - "Pure-function moves (D2 and its acceptance bullet): for each listed family, is the function that holds the decision today named, is its fate (move, fold only, stay) decided with the code bearing that out (for example attach.go dispositionCandidate, wait.go classifyStartupWindow and classifyDeadlineExpiry), and would a run that moves nothing fail the criteria?"
  - "Tripwire bound (D3): does the stated bound match what completionsignal_enforcement_test.go scans, and does some check stop a new file created for a moved rule from returning a negative-verdict marker or an error exit unseen?"
  - "Deletions (D5 corpus and tier1 tables, D6): does each deletion condition require the kept row, flow or case to assert the same outcome over the same branch, keep critical-case rows, and keep shell-side branches that only a real run reaches (for example the wrong-strand arm of the creel mail hook in hookcmd_integration_test.go, and the signalled and missing-executable sandbox probe cases in codexengine)?"
---

No lens is excluded: each of interactions, existing-paths, bound-breaker and walkthrough raised a finding at MEDIUM or worse.
