```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** The decision record holds no `Added after Discussion` entries. Its goal points:
- G1: one verb, `lym area show`, prints one contract for a hub and for one session.
- G2: inside, each folder a process may read and each it may write, per session as `area-session-folders` narrows it.
- G3: outside, each host exit by name, each socket a process may connect to, and the network, which stays open.
- G4: the list is read from the ruleset the area enforces, never written by hand beside it.
- G5: a doc page states the contract for a reader who has never used lym.

**Per change:**
- C1, `internal/areaengine/contract.go` (`ContractOf`, `Contract`, `InsideContract`, `OutsideContract`): traces to G1, G2, G3 and G4. The extra `Execute`, `Sockets` and `Signals` fields refine "inside" and "what it can reach outside". They are within the goal, not new scope.
- C2, the `hostExits` table and the `networkReach` and `scopedReach` constants in `contract.go`: traces to G3. The host exits and the network are not part of the Landlock ruleset, so G4 cannot apply to them. `TestContractOf` holds the table to `servedVerbs`. Not a finding.
- C3, `internal/areacli/show.go` (the `contract` field, `--task`, `describeSession`, `shownContracts` and `shownSession`): traces to G1 and G2. The session contract reuses `areaengine.SessionRuleset`, the same function `narrowSession` applies (`internal/areacli/session.go`). The two fix commits, c43c00caa and 484a39fc2, are part of C3.
- C4, the `show` Long text, the `areacli/doc.go` lines and the `areaengine/doc.go` lines: forced by C1 and C3.
- C5, `docs/area-contract.md`: traces to G5. Its line in `docs/overview.md` and the doc index entry are forced by C3 and C5.
- C6, `contract_test.go` and the `ServedVerbs` export in `export_test.go`: forced by C1 and C2.

Every change traces to a goal point or is forced by one, so the diff has no unrequested scope. It changes no ruleset, session-narrowing or supervisor code.

**Per decision:**
- G1: C1 and C3.
- G2: C1 and C3.
- G3: C1 and C2.
- G4: C1 and C3, only partly built (finding 1).
- G5: C5.

**Findings:**

1. Severity: LOW. Class: scope. Location: `internal/areacli/show.go`, `describeArea`.
   Summary: G4 asks for the list read from the ruleset the area enforces. `show` instead recomputes `areaengine.Ruleset(geom, file)` from the current area file and machine. The rules a running area enforces are the supervisor's `s.cfg.Rules`, fixed when it starts, which the `rules` verb answers and the session verb narrows below. Edit the area file after `lym area start`, and the printed contract differs from what is enforced. Yet `docs/area-contract.md` says the contract is "computed from the same ruleset the area applies".
   Evidence:
   - `internal/areacli/show.go:133`, `ruleset := areaengine.Ruleset(geom, file)` (diff 002);
   - `internal/areaengine/supervisor.go`, `handle`: `case VerbRules: return Answer{OK: true, Rules: s.cfg.Rules}`;
   - `internal/areacli/session.go`, `narrowSession`: `areaengine.HubRulesFromInside(hubKey)`;
   - `docs/area-contract.md:16` (diff 001).

   Fix: when a supervisor answers, print the contract from its `rules` answer, or name the difference in the doc and the `show` help.

I made no tool calls and created no throwaway repository.
