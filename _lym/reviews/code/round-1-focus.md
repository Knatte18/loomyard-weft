---
round: 1
focus:
  - "For each assertion or subtest removed from internal/driftcli (capture_integration_test.go, check_integration_test.go), which internal/driftengine or remaining driftcli test on main proves the same rule? Include refusal and reason text, the findings rendering, would_pass, and the no-scratch-capture conditions."
  - "In internal/driftcli/capture_integration_test.go, after the absent-marker case stopped reading the verb's result, does the subtest still check what its name and comments say, and is what the built verb does on a failed capture still proven?"
  - "Does the new TestCheckResult table in internal/driftcli/checkresult_test.go, with the trimmed integration test, still prove the path from a real check to the printed skip and faults that the removed integration subtests covered?"
  - "Are there cases left in the internal/driftcli integration tests (capture, check, amend, anchor) that still repeat engine capture or compare cases, and are any helpers or constants now unused after the cut?"
  - "Does the change description give the package's test lines before and after, as the record's Done when asks, and do any quoted figures match the diff?"
  - "Do the edited headers and test comments in the changed driftcli test files describe what the tests now do and follow the repository's comment conventions?"
---

Seed focus for a test-only cut in internal/driftcli. The main risk is a rule that lost its only proof.
