---
round: 2
focus:
  - "internal/gatecli/testdata/junit: check every committed JUnit recording against sources.txt and the paths inside the XML; settle whether any recording holds a path or text pytest did not write, and whether internal/gatecli/junit_test.go's expectation matches the recording it reads."
  - "internal/gatecli/farmpython_integration_linux_test.go, requireManagedPython: settle whether a skip names the prerequisite the host lacks, and whether uv's own stderr reaches the skip or failure message."
  - "internal/gatecli/farmpython_integration_linux_test.go, the gate closure of the Python round-trip test: settle whether a gate call that exits 1 before any run record exists reports the gate's output instead of panicking."
---

Focus entries restate the sites; they cap no severity and state no verdict.
