---
round: 2
focus:
  - "internal/stopclass/stopclass_test.go: do the tests fail when the string value of any Level or Verdict constant in internal/stopclass changes? The Level values are meant to match the strings dobbyengine.AutonomyLevel holds (internal/dobbyengine/config.go, internal/beamsetting/beamsetting.go)."
  - "internal/stopclass/stopclass_test.go, TestSettle_TableRows, with any test-only export file of the package: does a class present in the settlement table in stopclass.go but absent from the test's rows, or the reverse, fail the suite?"
  - "internal/stopclass/doc.go: does the package doc document only its own package, as PATTERN-code-conventions asks, and do its statements about what Settle counts and answers match the code in stopclass.go?"
  - "pattern/PATTERN-leaf-packages.md, the text on internal/stopclass: is every statement true of the tree at HEAD, including any about who reads the settlement table?"
---

The entries cover the sites where the diff's test coverage and prose were last in question.
