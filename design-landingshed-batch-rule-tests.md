# Tier0 table tests for the landing batch rules

`landingshed-batch-rule-tests` · Note · enhancement, landing

## Seen (2026-12-03, broad-tests-loomcli's timing)

The landing batch's take, judge and bisect rules in `internal/landingshed` have no tier0 table tests.
Only loomcli's tier1 flows reach them, so a change to those rules is checked only through slow end-to-end runs.

## Idea

Add tier0 table tests for the take, judge and bisect rules in `internal/landingshed`,
so loomcli's tier1 flows need to cover only the wiring.
