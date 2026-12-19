```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions** (the board entry's `## Goal`; the record has no `Added after Discussion` entries and no `## Rulings`):
- **G1:** tell the hub's orch which approved files lag the shipped policy. Use an existing orch notice path, name the file and the keys that differ, and never edit an approved file.
- **G2:** stop the repeated absent-`.claude` notice the narrower way the code allows. If that needs a tenter change, ask `ten:orch`.
- **G3:** prove both with rows in the existing tests of `internal/tenting`.
- **G4** (`## Not changed`): `cs`, `sbone` and `lyt` stay tented. Nothing should change here, and nothing does.

**Per change:**
- **C1** — `internal/tenting/policylag.go` (`AgentPolicyLag`, the embedded shipped policy) and the export of `tenting.AgentPolicyFile` (`tenting.go:675`) → G1.
- **C2** — `TenterPolicyDeps.LagLine`, `TenterPolicyState.Lag` and the lag post in `watchTenterPolicy` (`internal/dobbyengine/tenterpolicy.go:21-84`), plus the `LagLine` wiring in `hubTenterPolicy` (`internal/beamcli/dobbyprime.go:207-214`) → G1. The dobby's tenter policy watch `Notice` is an existing orch notice path, and nothing writes `_tenter/`.
- **C3** — `internal/tenting/tenterlines.go` (`WithoutSkippedReadOnlyLines`) and its wiring in `runTenter` (`cmd/lym/main.go:121`) → G2. It takes the first option the entry offers, "a grant on a path that may be absent is not warned about". It needs no tenter change, so no `ten:orch` ask is due. In the shipped policy, `worktree-claude` is the only `missing: skip` entry (`agentpolicy/grants.yaml:626-628`).
- **C4** — `TestAgentPolicyLag` and `TestWithoutSkippedReadOnlyLines` in `internal/tenting/tenting_test.go` → G3.
- **C5** — the new rows and harness changes in `internal/dobbyengine/tenterpolicy_test.go` → forced by C2.
- **C6** — doc and comment updates → forced by C1–C3:
  - `internal/dobbyengine/doc.go` lag paragraph (lines 725-727)
  - `loop.go:292-293`
  - the `tenting.go` package doc (lines 22-23)
  - `docs/overview.md` dobbyengine row
  - the `AgentPolicyLag` line in `pattern/PATTERN-sole-parsers.md`
- **C7** — the `docs/research/README.md` index entry and the outcome preamble of `trial-step3-rer-c9a015-decisions.md` → forced by `PATTERN-research-preamble`, since the change acts on that report.
- **C8** — the three budget-alert bullets removed from `internal/dobbyengine/doc.go` → forced by C6 together with `PATTERN-file-length`. `doc.go` sits at exactly 1000 lines after the diff. Commit `ea911eaf` says the removal keeps the file within the cap. Whether that drops contract text is another lens's question.

No change traces to no decision. No commit carries a `Pattern-Departure:` trailer.

**Per decision:**
- **G1** ← C1, C2 (and C6, C7 forced).
- **G2** ← C3 (and C6 forced).
- **G3** ← C4. This is a partial match: see the finding below.
- **G4** ← no change needed, and none made.

**Findings:**

1. **LOW · scope** · `internal/tenting/tenting_test.go:686` (`TestAgentPolicyLag`) and `:721` (`TestWithoutSkippedReadOnlyLines`)
   - **Summary:** G3 asks for "rows in the existing tests of `internal/tenting`", but the diff proves both changes with two new top-level test functions. The change description does not name or explain this departure.
   - **Evidence:** the board entry `## Change` bullet 3 (`_lym/discussion/decision-record.md`, Goal block) and diff piece `006-internal-tenting.diff` lines 556-651. `_lym/landing/summary.md` is silent on the test placement.
   - **Mitigation:** both behaviours are new, and no existing table test in `internal/tenting` covers a key comparison or a stderr filter, so the test-economy rule admits a new function for each. The finding is only the unacknowledged difference from the entry's wording.
   - **Fix:** fold the rows into an existing table test that fits, or add a line to the change description's design decisions saying that no existing test covers either behaviour, so each got its own table test.

Tool calls: none. My inherited context held the board entry, the decision record, the diff pieces, the summary and the commit log.
