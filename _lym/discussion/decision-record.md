## Goal

```markdown
The shipped agent policy in `internal/tenting/agentpolicy/grants.yaml` sets `network.local_tcp: deny`.
vstest's test host binds a loopback socket to talk to its runner, and the tent denies the bind with `SocketException` 13,
so tier0 in a tented Darn-Write on `cs` ran no tests (run cs-quantity-isnegative, 2026-12-18).
Under the older policy, cs-quantity-iszero's tests passed in a tent on 2026-12-17.

A fix lets a tented start bind and connect on loopback for the language rows that need it, at least C#,
without opening other local TCP.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): Loopback through tenter's lym-agent fixture at v0.15.0

Decision: The fix is network.local_tcp: allow in the shipped agent policy, which under the namespaces layer opens only the tent's own loopback and keeps the host's closed. It starts in tenter: ly:orch asks ten:orch for the lym-agent fixture change with an escape test and a v0.15.0 release. This task waits for that tag, then bumps go.mod to v0.15.0 and copies the fixture into internal/tenting/agentpolicy/grants.yaml. Until the tag, the writer hands off with a halt naming the wait; the orch resumes the run when ten:orch reports the tag.

Rationale: The pin test keeps our policy equal to tenter's fixture, so tenter must move first; the tent's own loopback is private to it, so a policy-wide allow opens no host port, and keeping the fix here rather than in T6 lets C# tests run without waiting on budget-findings-halt-landing.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
