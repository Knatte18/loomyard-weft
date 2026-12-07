```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix change set.

**1. BLOCKING: cross-hub authority goes to `orch-N` strands.**
- **Changed text:** `internal/orchcli/remotecontrol.go`, `turnOnRemoteControlForStrand`, the new `from.Shortname != parsed.Shortname` branch.
- **Problem:** the only role check before it is `creelengine.IsOrchStrand(caller)`, which accepts `orch-N` (`agentname.MatchesRole`). A caller `aa:orch-2` whose repository the target hub lists passes `hubTrusts` and signs as the target hub's `REMOTECONTROL` program.
- **Evidence:** `PATTERN-agent-addressing`, "Across hubs", says "authority goes only to the exact orch names of a hub whose repository name `creel.trusted_hubs` lists". `internal/creelengine/receive.go:296` enforces this with `name.Role != agentname.RoleOrch`.
- **Fix:** the cross-hub branch should also require `from.Role == agentname.RoleOrch`, with a test row for an `orch-2` caller.
- **Origin:** the review's F1 fix proposed `IsOrchStrand`, so the proposal itself is wrong here.

**2. LOW: no test catches swapped trust arguments.**
- **Changed text:** `internal/orchcli/remotecontrol_test.go`, the `c.hubTrusts = func(string, string) ...` fake.
- **Problem:** the fake ignores both arguments. A call written as `c.hubTrusts(from.Shortname, parsed.Shortname)` would pass every row, and it would grant authority from the caller's own trust list instead of the target's.
- **Evidence:** `TestHubDirectory`'s new subtest covers only `directory.trusts`, and nothing covers `HubTrusts`' argument order. This guards an authorization check.
- **Fix:** have the fake trust only `("oth", "tst")`.

I found nothing else wrong in the other changed branches (empty caller, pending command, marked self, `Changed("strand")`, `paneStrandAmong`, `PendingCommand` and its server case). The `pending-command` server case and `GoClient.PendingCommand` have no end-to-end test, which I don't count as a finding.

Throwaway repositories created: none.

Tool calls:
1. Grep of `internal/creelengine/receive.go` and of the integration and smoke tests: my context lacked how creel decides which sender role is trusted, and whether other tests call the changed verb.
