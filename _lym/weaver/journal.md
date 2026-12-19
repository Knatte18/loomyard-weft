## Batch 01-cmd-wiring-table, attempt 1

cmd/lym after card 1: 11665 test lines and 97 top-level tests, against 11782 and 112 before.
Change description, cmd/lym list: each folded test's rule is now a row of TestRootWiring under the check of its area;
the other redundancy candidates, TestCLITree_EveryCommand (cited by PATTERN-cli-cobra, D6) and
TestCLIForm_EveryCommand (//lym:only marker, D6), are kept.
The redundancy report is in .scratch/test-redundancy-test-cut-cli-misc.md.

Reads:
- `cmd/lym/main_test.go` lines 40-72: TestRootWiring and its row table
