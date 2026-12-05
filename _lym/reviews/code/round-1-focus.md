---
round: 1
focus:
  - "internal/farmserve/ramroot.go, language.go, dotnet.go, golang.go: does the run-home creation cover both a new and an emptied run directory, with mode 0700 and without clobbering existing contents, and do failures propagate?"
  - "internal/farmserve/dotnet.go: is the shared-memory path the one .NET uses under a home with no XDG_RUNTIME_DIR, as the Goal's ENOENT path shows?"
  - "internal/gatecli/dotnetfixture_integration_test.go and redfirstdotnet_integration_test.go: does a skip now fire only when dotnet is missing from PATH, while a probe that runs and errors, a failed nuget locals and a failed restore fail the test?"
  - "Scope against the Goal: the board entry asks for the home fix and the skip narrowing only; is any change in the diff beyond that, such as the golang.go and doc.go edits?"
  - "Test economy in ramroot_test.go and runsession_integration_linux_test.go: do the two new tests overlap, and does either assert only what the other already covers?"
  - "Commit trailers: does the Root-Cause trailer on 914e8927a name the defect the diff removes, with a decision record alone as the answer key?"
---

The decision record holds only the board entry's Goal, so the measuring stick is that entry.
The range holds one fix commit and a doc-comment follow-up, which the gate's comment lint covers.
