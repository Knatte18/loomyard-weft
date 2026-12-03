# Fixing the code review of the hub event record, round 1

A `lym gate test --tier 1` run over `cmd/lym` fails on the test-only-code guard for `internal/hubevents.ReadSpan`, a reader the decision record exports for later parts.
The guard's allowlist has a temporary entry kind for farm parts only, so a beam part that lands a reader ahead of its caller has no stated way to pass it.
