---
round: 1
focus:
  - "internal/gatecli/pytestcounter.go and tierrun.go: does exit code 5 read as exit 0 with zero tests in every place the tier's result is judged (verdict, green record, halt code, call exit, farm rerun cause), and does any other non-zero exit fail the tier naming the code and a missing or unreadable XML file?"
  - "internal/gatecli/tiers.go and trx.go: is the gate's --junit-xml word placed at the front of {args}, are the call's own --junit-xml and --junitxml refused beside the vstest handling, and does the farm word stay unquoted outside the {args} quoting and absent from the build command?"
  - "internal/gatecli/junit.go: does the reader count a collection error as a failure named by its node, and handle the recorded files (error element with message collection failure, empty testsuite, nested testsuites)?"
  - "internal/farmserve and internal/farmwire: is the JUnit variable one farmwire constant, set in the run's final env to a file in the run's temporary directory only when the request asks, are results-chunk frames each at most MaxChunkBytes and sent ahead of the RunResult, and is the 32 MiB cap enforced with no file sent above it?"
  - "internal/gatecli/farmresults.go, farmroute.go and the farm attempt path: are chunks written into the run's results directory, does a missing or oversize file give no verdict so the tier reruns on this machine, and does farmBar keep a multi-invocation junit tier local?"
  - "internal/gateslot/tiers.go and template.yaml: does tier validation require results: junit and {args} for counter: pytest, and do the config and template changes stay within the record's scope?"
  - "Tests against the record's acceptance criteria and PATTERN-test-stand-ins and PATTERN-test-speed: tier0 over recorded JUnit files with sources.txt naming command, date and pytest version, tier1 contract test skipping without python3 or pytest, and test economy over junit_test.go, junit_integration_test.go, farmresults_test.go and tierrun_test.go."
  - "internal/lymcwd/enforcement_test.go: a removed assertion line in a test that exists at the base; check it against the Loosened-Check rule."
---

Seed focus drawn from the decision record's D3 and its acceptance criteria against the diff's file list.
