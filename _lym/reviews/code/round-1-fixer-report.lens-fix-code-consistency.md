```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change set agrees with its surroundings, and rerun F1's search over the docs that list drift activity sources.

Unchecked findings: none. I reran F1's search.

no findings

F1's set is the docs that list the files `driftengine.Active` probes. The only doc that does is `agentActivityFor`'s, at `internal/loomcli/looparm.go:223`. It now names the capture marker, capture lock and compare marker, matching `Active`'s probe list at `internal/driftengine/spawn.go:448`.
`Active`'s own doc at `spawn.go:446` ("running or queued for a slot") already agrees.
Line 227 of looparm.go says "a drift lock a dead process left reads free". That still holds for the marker, which `ProbeLock` probes the same way.
The doc at `driftcli/doc.go:60` and the one in `driftcli/cli.go:403` describe `status`, which reads the capture lock and compare marker. The review deliberately left `verbStatus` on those, so this is no twin of the fix.

Tool calls:
1. Grep for docs listing drift activity sources, plus `Active`'s doc. My context did not show the other docs or the doc above `Active`.
2. Grep for mentions of the drift lock or capture lock outside driftengine, to find sibling activity docs my context lacked.

Throwaway repositories created: none.
