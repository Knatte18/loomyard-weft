The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/python-gate-plans/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gateslot.TestConfig_LanguageRowReads/python:
internal/gateslot/config_test.go:182: Config{Scoper: "python"}.RedFirstMode() = python-checkout; want none

github.com/Knatte18/loomyard/internal/pythonimpact.TestChangedTests/AFunctionDefinedTwiceCountsOnceWithItsLastDefinition:
internal/pythonimpact/changedtests_test.go:107: ChangedTests(["tests/test_calc.py"]) mismatch (-want +got):
[]pythonimpact.ChangedTest(
- 	{{File: "tests/test_calc.py", Name: "test_twice"}},
+ 	nil,
)

github.com/Knatte18/loomyard/internal/pythonimpact.TestChangedTests/AChangedDecoratorChangesItsTest:
internal/pythonimpact/changedtests_test.go:107: ChangedTests(["tests/test_calc.py"]) mismatch (-want +got):
[]pythonimpact.ChangedTest(
- 	{{File: "tests/test_calc.py", Name: "test_scales"}},
+ 	nil,
)

github.com/Knatte18/loomyard/internal/pythonimpact.TestChangedTests/AChangedBodyChangesItsTest:
internal/pythonimpact/changedtests_test.go:107: ChangedTests(["tests/test_calc.py"]) mismatch (-want +got):
[]pythonimpact.ChangedTest(
- 	{{File: "tests/test_calc.py", Name: "test_adds"}},
+ 	nil,
)

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
