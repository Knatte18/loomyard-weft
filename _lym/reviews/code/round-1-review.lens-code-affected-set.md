```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for every caller, test, doc, template and rule document it affects, and checked whether the diff left any of them wrong.

**Affected set per change**

- **`sandboxhub.ReadFacts` signature `(caller, target)` → `(caller, req)`.** Callers are `Admit` at `judge.go:78` and the broker handler at `handler.go:115`, which now passes `req.Sandbox.hubRequest()`. No test calls `ReadFacts` directly. Covered.
- **`judgeCaller` gets the row; new `permits` and `sessionAdmitted`; `Permits` is unchanged.** `Permits` keeps its contract and its doc comment ("no task slug") still holds. `RunMayWrite` callers in `boardcli/runsettings.go:276` and `tendercli/cli.go:178` are unchanged and keep run-session-only behaviour. Covered.
- **New `MayDefer`.** Its one caller is `driftcli/amend.go:120`. The `checkParentCaller` seam test in `driftcli/amend_test.go` gets the permit through an injected function, so it is unaffected. `TestRunMayWrite` now drives `MayDefer` too. Covered.
- **Judge refusal wording changed** (now adds "bar an orch of that hub, which sends … alone"). I grepped tests for the old phrases; none assert them. `TestJudge` asserts the new phrase. Covered.
- **Broker refusal wording changed** (`decidesandbox.go`). No test asserts the old text; `TestDecide` asserts the rule only. Covered.
- **Help text: a new orch line in `HelpText`, and the `lym sandbox` long help.** No golden or test asserts either text. Covered.
- **Row gets `OrchSends`; new `OrchMaySend` and `OrchRows`.** Users are the judge, `ReadFacts`, the broker and `HelpText`. The `table.go` file header was updated. Covered.
- **`newCallerScope` split into `parseCallerName` and `placeCallerScope`.** Other callers are `decide.go:50` and `decidegit.go:39`, through `gitCallerScope`. Behaviour is unchanged: the same refusal text, and the exact-`orch` check is kept. Covered.
- **The admission rule in docs and rule documents:**
  - `docs/overview.md` sandboxhub entry: updated.
  - `docs/overview.md` strandbroker entry (line 456): generic, still true.
  - `driftcli`, `sandboxcli`, `sandboxhub` and `strandbroker` `doc.go`: updated, with a wording tension (finding 3).
  - `pattern/PATTERN-strand-broker.md`: updated, same tension.
  - The `PATTERN.md` strand-broker one-liner: still true.
  - `docs/sandbox-howto.md` and `docs/sandbox-hub.md`: no claim about who may call.
  - The `creel.sandbox_hubs` template comment: stale (finding 2).
- **The study the task was filed from** (`docs/research/area-trial-sandboxes-round-3.md`, finding "Filed as `drift-defer-parent-only`"): the diff acts on it but updates neither its preamble nor its index entry (finding 1).
- **Declared PATTERN changes:** the directive declares none, so nothing to check.
- **Commit messages:** one commit, `f7d665e2b`, with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none are needed.

**Findings**

1. **BLOCKING — consistency.**
   - Location: `docs/research/area-trial-sandboxes-round-3.md` preamble (lines 3–14) and its index entry at `docs/research/README.md:399-405`.
   - Summary: the change acts on the study's finding at lines 230–232 ("`lym drift defer` is refused to every caller but the run's own orch … Filed as `drift-defer-parent-only`"). `PATTERN-research-preamble` requires such a change to update the report's preamble and its index entry in the same change, and the diff updates neither.
   - Effect: the outcome still reads "nothing has yet acted on the other findings", both in the preamble and in the index entry.
   - Fix: append the orch deferral to the preamble's `outcome` and to the index entry's outcome, the way earlier commits (8f35ed38e, 1886d6e76, 42fdabfad) added theirs.
   - Evidence: `pattern/PATTERN-research-preamble.md` Rule, last bullet; `docs/research/area-trial-sandboxes-round-3.md:3-14, 118, 230-232`; `docs/research/README.md:399-405`.
2. **LOW — consistency.**
   - Location: `internal/creelconfig/template.yaml:5`.
   - Summary: the shipped comment on `sandbox_hubs` says listing a hub lets "this hub's run sessions" write, create tasks, pause, resume, revive and defer. It does not say the listing hub's orch may now defer as well. An operator reading the template therefore under-reads what the grant admits.
   - Fix: add that the hub's orch, numbered or not, may also defer a run's drift baseline.
   - Evidence: `internal/creelconfig/template.yaml:5`.
3. **NIT — consistency.**
   - Locations: `internal/strandbroker/doc.go:60-61`, `pattern/PATTERN-strand-broker.md:81-83` and `internal/sandboxhub/doc.go:26-27`.
   - Summary: each place keeps an "admitted only for/from a task strand (run session)…" sentence and then admits an orchestrator in the next sentence. The "only" claim is now false as written.
   - Fix: drop "only", or fold the orch exception into the same sentence.
   - Evidence: the diff hunks for those three files.

**Tool calls**
1. A grep of tests, docs and rules for the old refusal texts, `HelpText` assertions and `ReadFacts` callers, plus a list of the docs that mention sandbox. My context had no search for consumers of the changed messages.
2. A grep of `docs/sandbox-hub.md` and `docs/sandbox-howto.md`, and a read of the round-3 study's preamble and finding lines and its `docs/research/README.md` entry. I needed to know whether docs or the source study described the old admission rule.
3. A read of the round-3 study's finding lines, `pattern/PATTERN-research-preamble.md`, and the git history of the study and of `f42e5fb54`. I needed to confirm the study's finding is the one this task acts on and what the preamble rule requires.
4. A grep of test helptext assertions, the `MatchesRole` definition and `docs/getting-started.md`. This checked for help goldens and for the numbered-role contract.
5. A grep of the `docs/overview.md` strandbroker and driftcli entries, and of the orch/sandbox wording in `PATTERN.md` and creelconfig. These overview and config docs describe the admission and my context lacked them.
6. A read of the `sandbox_hubs` comment in `internal/creelconfig/template.yaml` and the creelconfig sandbox docs. This is the shipped config text that describes what listing a hub grants.

I created no throwaway repositories.
