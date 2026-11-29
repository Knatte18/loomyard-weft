---
round: 2
focus:
  - "In internal/testkit/ghrec/recordings_test.go, read TestReplay_FailsWithTheTextTheClientReadWhenRecorded and TestRecorderAndReplay_BindTheTestsOwnValues: does each case of the former pin behaviour no other test covers (PATTERN-test-speed), and does every behaviour the diff adds for a recorded failure (a transport failure, a failed read of an answer body, the placeheld error text) still have a test asserting it?"
  - "Do the former test's name, doc comment and structure match the cases it now holds?"
  - "Does the wording in _lym/landing/summary.md about which recorded failures are tested match the tests in internal/testkit/ghrec/recordings_test.go?"
---
