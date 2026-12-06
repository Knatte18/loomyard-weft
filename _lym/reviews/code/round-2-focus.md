---
round: 2
focus:
  - "internal/gatecli/redfirstpython_test.go: does any test hand a JUnit file to the code that was not copied unchanged from a recording under internal/gatecli/testdata/junit?"
  - "internal/gatecli/redfirstpython_test.go: does the call test drive the real fabricengine base export and commit read over a hermetic git repository, standing in only the tier runner, and sit at the lowest tier that fits?"
  - "internal/gatecli/redfirstpython.go, internal/pythonimpact/derive.go, internal/pythonimpact/narrow.go: is each of the .venv and conftest.py names declared once and referenced everywhere?"
  - "internal/gatecli/redfirstpython.go judgePythonRedFirst and run: can a changed test that no tier ran, while another test passes, still yield the green exit?"
  - "internal/gatecli/redfirstpython.go run: does the no-test reason name pytest's exit code when it is non-zero?"
  - "internal/pythonimpact/changedtests.go testDefinitions: does a changed class-level decorator count as a change to every test of that class?"
  - "docs/overview.md red-first paragraph and scoper line: do they describe the Python checkout run, its unjudged cases and the --card scope?"
  - "_lym/landing/summary.md Merge danger section: does the blast radius cover the changed shipped python row of the language table?"
---

Round 1 raised the issues these entries point at; each entry asks the question a fresh read of the diff must settle.
