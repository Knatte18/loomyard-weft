No findings.

Every recording in `testdata/junit` is now read by a tier0 test. `class-parametrized.xml` was the only one missing, and `junit_test.go` now reads it. The other four were already read there.

I read only that directory and grepped the test files for each recording name, so I did not check the rows' expected values against the XML.

Tool calls (1 of 6):
1. `ls testdata/junit` plus a per-file grep over `*_test.go`. My context had no list of the recordings or of which tests read them.

No throwaway repositories were created.
