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

### Added after Discussion (parent, 2026-12-18): Bump to tenter v0.13.1 carrying only the local_tcp fixture change

Decision: Replaces the v0.15.0 entry. tenter tags v0.13.1 from v0.13.0 with only the lym-agent fixture's network.local_tcp: allow and its escape test; this task bumps go.mod to v0.13.1, copies that fixture into internal/tenting/agentpolicy/grants.yaml and adds the red-first assertion in one commit. T6 tent-policy-agent-cache keeps the move to v0.15.0.

Rationale: v0.15.0's fixture also carries T6's agent_cache and private-size work, which lym at this base cannot run, so every tented start would be refused; a patch tag keeps this task narrow and lets it land ahead of T6, which is the record's reason for it.

### Added after Discussion (parent, 2026-12-19): No test seam: the fault is in policy data the red-first overlay never swaps

Decision: Land with the new local_tcp assertion in TestAgentPolicy_MatchesTenterLymAgentTestData, without a red-first pass of the gate; embed nothing to make a seam.

Rationale: The defect is network.local_tcp: deny in grants.yaml plus go.mod's tenter version; the red-first overlay swaps only a base's non-test Go files and embedded files, so the base run reads the fixed file. The assertion does fail on the base's real tree, and embedding the policy only for the gate adds production code with no other use.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
