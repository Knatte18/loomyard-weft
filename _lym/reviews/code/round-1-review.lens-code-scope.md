```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The record's `## Goal` holds these goal points. The record has no `Added after Discussion` entries.
- **G1:** admit the listing hub's orch role, `orch` and `orch-N`, to the sandbox permit for `drift defer` on the host.
- **G2:** the same admission through the strand broker.
- **G3:** every other strand of the prime stays refused.
- **G4:** the permit reaches no hub the listing hub does not list.

**Per change**
- **C1:** `internal/sandboxhub/table.go` adds the `Row.OrchSends` mark, sets it on `drift defer` alone, and adds `OrchMaySend` and `OrchRows`. Traces to G1 and G2, and keeps the admission to `drift defer` alone.
- **C2:** `internal/sandboxhub/sandboxhub.go` and `judge.go` add `permits` and `sessionAdmitted`, which take an orch only when the row allows it. They also change `judgeCaller` to take the row, `ReadFacts` to take the whole request, and the refusal wording. Traces to G1, G3 and G4: the sandbox-list check and the own-hub refusal are unchanged, and non-orch prime strands still fail `sessionAdmitted`.
- **C3:** `internal/sandboxhub/sandboxhub.go` adds `MayDefer` and `mayWrite`; `RunMayWrite` and `Permits` behave as before. Traces to G1, the `lym drift defer` host verb.
- **C4:** `internal/driftcli/amend.go` makes `callerBy` call `MayDefer` for `defer` only. Traces to G1; `amend` is unchanged.
- **C5:** `internal/strandbroker/decidesandbox.go` changes `sandboxCallerScope` to take the request and admit an orch, numbered or not, for an orch row only. `decide.go` splits `newCallerScope` into `parseCallerName` and `placeCallerScope`, and `handler.go` passes the request to the early check and to `ReadFacts`. Traces to G2 and G3. The split is forced by C5, and the other broker verbs keep the exact `orch` role match.
- **C6:** `HelpText`, the `lym sandbox` Long text, the doc comments of `sandboxcli`, `sandboxhub`, `strandbroker` and `driftcli`, `docs/overview.md`, and `pattern/PATTERN-strand-broker.md`. Forced by C1–C5, which made their text stale.
- **C7:** the new rows in `TestJudge`, `TestRunMayWrite` and `TestDecide`. Forced by C1–C5.

**Per decision**
- **G1:** built by C1, C2, C3 and C4.
- **G2:** built by C1 and C5.
- **G3:** built by C2 and C5. A non-orch prime strand still fails `sessionAdmitted` on the host and the `own.Slug` check in the broker. An orch on any other row is refused by `judgeCaller` and by the early `OrchMaySend` check.
- **G4:** built by C2 (`permits` still requires `slices.Contains(sandboxes, target)` from the caller's own hub's list) and by C3 (`mayWrite` still checks the machine record of hubs).

No change widens another verb. `boardcli/runsettings.go:276` and `tendercli/cli.go:178` still call `RunMayWrite`, which passes `orchAdmitted=false`.

**Findings:** none.

**Tool calls:** none.
