---
round: 1
focus:
  - "Fold isolation in internal/viewcli (header_linux_integration_test.go, actions_linux_integration_test.go): the header steps' server, replaced binary, held lock, shuttle-file mode, settings and recorded outcomes live on the hub or until the test's cleanup. Do the inbox-action steps still start from a state where their assertions test what they did on a fresh hub?"
  - "Kept rules: compare the two former tests with TestViewHalts_HeaderSwitchesAndInboxActionsAct. Is every assertion, skip path and platform branch (the kernel without tenter's grants included) still reached, and does a failed or skipped header step end or continue the flow as the record asks?"
  - "SkipPush in seedRun (hubs_test.go): does every caller's assertion still check what it says without a pushed pair, and is the new comment's claim about when the view reads origin true in production code?"
  - "Scope: other viewcli tests still copy a hub per test (hubs, runpanels, boardwrites, serve, farm and dev test files). Did the work miss a fold that would clearly cut processes or git calls, or a per-test pair build?"
  - "Measure and change description: does what is committed state processes, git calls and top-level tests before and after, or say that little is shed, as the record requires?"
---

The diff is one commit across three test files. It merges two tests onto one hub and stops pushing seeded pairs.
