---
round: 1
entries:
  - key: nested-start-hidden-login-file
    status: closed
    finding: F1
    reason: "feb76e329 makes forAgent fill login_file with a new empty file (emptyLoginFile in internal/tenting/tenting.go) when Inside(), outside lym's temp root because tenter refuses a login file under a write grant; the hub test again passes the production account and a66c90df1 pins the empty file."
  - key: research-preamble-stale
    status: closed
    finding: F2
    reason: "7384bf669 changes the outcome in docs/research/tent-grants-by-tool-query.md and its docs/research/README.md entry to an open; line naming the private /tmp and home, the nested start's temp directory and the read-only ~/.nuget/packages grant."
---
