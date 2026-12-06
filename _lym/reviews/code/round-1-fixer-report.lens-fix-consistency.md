```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F2 change set for consistency with its surroundings (the lens fix-consistency).

Findings:

1. **LOW**: `internal/slackengine/doc.go:20` says "every start of the relay from inside the area starts the daemon first, while some orch's button is on". `ensureThroughArea` now starts nothing for a hub that is not configured, and nothing with whileAway under a presence other than slack. The sentence stays accurate only if "start of the relay" means a start that is actually asked for.
   - The `ensureThroughArea` doc comment at `start.go:311-312` was updated for these exceptions.
   - Twins at `start.go:150` (`EnsureRelay`: "There startCreel first starts the hub's creel daemon while some orch's button is on") and `start.go:161` (`EnsureRelayWhileAway`: "as it does for EnsureRelay") were not.
   - `slackcli/doc.go:55-56` ("Inside an area `start`, `away` and switching a slack button on start it before they ask for the relay… only while some orch's button is on") has the same gap for an unconfigured hub.
   - A reader of `EnsureRelayWhileAway` would not learn that a terminal presence now skips the daemon start.
   - The `EnsureRelayWhileAway` comment is the most noticeable gap, since it states the call is "as it does for EnsureRelay".

2. No other twin was missed.
   - `StarterWithArea` has a single caller, `relay_test.go`, and it now passes the added status argument.
   - The new test rows match the new branch order.

Tool calls:
1. `grep` for "creel daemon" in `slackengine` and `slackcli` non-test files, to find sibling docs that state when the daemon starts.
2. `sed` over `start.go:145-170`, `doc.go:17-24` and `slackcli/doc.go:50-58`, to read the exact twin wording; my context had only the pre-change `start.go` text and no copy of either `doc.go`.

No throwaway repositories created.
