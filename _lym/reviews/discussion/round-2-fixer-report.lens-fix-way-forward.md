```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked that each refusal, way forward and test row the fix introduced can be reached and leads to progress.

**MEDIUM — D4, the new link refusal ("The start's resolution refuses a start whose value is a link, lies beneath a link or does not lie beneath `~/.cache/lym-agent/`, where it refuses an older policy today. That refusal carries the operator-approval mark…").**
The record never says which way forward the link refusal names.
Only the Bound says the operator removes the link from a host shell.
Read alongside "where it refuses an older policy today", the refusal would carry the older-policy way forward: copy and re-approve the policy.
Re-approving does not clear a planted link, so the halted run's operator gets a step that makes no progress.
Evidence: the older-policy refusals in `internal/shuttleengine/tenter.go` point at `confinement.OutdatedAgentPolicyWayForward()` or at re-approval.
D4's text names the removal only in its Bound ("A subdirectory a session replaced with a link refuses that hub's later starts until the operator removes it from a host shell").

**LOW — D2 criterion ("gains assertions that the nested code writes … through a tent setting's variable, beneath the hub's agent cache").**
That state may be unreachable in the named test as it stands.
Tent settings come from the hub's language row.
`hubgeom.sessionEnv` says a hub whose gate config is not yet written names no row and adds no setting, and the `internal/hubforge` package that builds `CopyHub`'s hub has no reference to `gate.yaml`, `gateslot` or `languages`.
Unless the test stages a language row, the nested start gets no tent setting to write through.
The criterion does not say to stage one.

**LOW — D6 criterion (a `TestTentAccount` row "for a session launch").**
The session case of `TestTentAccount` starts through `startTentSession(t, cfg, tenter, tt.accounts)`, which takes no `tenterSeams`.
The `seams.path` the code-run and revival rows use to inject a `PATH` does not reach that case.
A session row that pins a resolved `PATH` needs that seam threaded through `startTentSession`, and the criterion does not name this step.
Evidence: `internal/shuttleengine/tenter_test.go` around lines 943-963.

I created no throwaway repositories.

Tool calls:
1. I read `tentConfinement`'s `PATH` handling in `internal/shuttleengine/tentaccount.go` and the `checkStart` refusal texts in `tenter.go`, which my context lacked, to see how a resolved `PATH` and the older-policy way forward surface.
2. I read `TestTentAccount`'s assertion loop in `tenter_test.go` (lines 940-1000), which my context lacked, to see whether a session row can inject a `PATH`.
3. I grepped `internal/testkit/hubforge` for a gate config or language row, which my context lacked, for the D2 row's state. It found nothing because the package lives elsewhere.
4. I located `CopyHub` in `internal/hubforge` and grepped it for a language row and `startTentSession` for seams, which my context lacked, for the D2 and D6 rows.
