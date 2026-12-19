```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what reads it or describes it, and whether the diff covers it.

**Per change: the set I found, covered or not**

1. **`shellguard.Rows` gains a fourth argument, the language row.**
   - Callers: claudeengine `settings.go`, `manifest.go` and its `init`; codexengine `guards.go` and `manifest.go`. Covered.
   - Tests: `cmd/lym/norecoverydeny_test.go`, `orchcli/denypython_integration_test.go`, the shellguard tests, the claude and codex engine tests, `shuttleparity/seats_test.go`. Covered.
   - Rule doc `pattern/PATTERN-language-table.md` (§The table) says a site that reads every row is "handed the shipped table at its call". `Rows` reads `langtable.Shipped()` itself at `internal/shellguard/rows.go:656`, so it is not handed the table. Not covered; finding F1.
2. **New `foreign-script` row and `SwitchDenyForeignScripts`.**
   - Switch maps in both engines: covered. `shellguard/doc.go`: covered. `claudeengine/doc.go`: covered. `codexengine/doc.go` lists no rows, so nothing to update.
   - `docs/overview.md:966-972` lists Claude's `PreToolUse(Bash)` guardrails one by one, and `docs/overview.md:1006` lists the rows Codex installs and what decides each. Neither names the new row or its non-interactive condition. Not covered; finding F3.
   - `docs/languages.md`: covered.
3. **The `foreign-script` row refuses `python`/`python3` in non-python hubs, whatever `shuttle.deny_python` says.** Readers of that switch's meaning:
   - The python row's `pythonRefusal` text (`internal/shellguard/rows.go:90`).
   - The `deny_python` comment in `internal/shuttleengine/template.yaml:14`.
   - The python guard sentence in `docs/overview.md:967`.
   - `docs/python-hub.md:192`, which stays correct for a Python hub.
   
   The first three still promise that switching it off lets Python through. Not covered; finding F2.
4. **The hard-coded `perl`/`ruby`/`php` list.** Rule docs `pattern/PATTERN-code-conventions.md` (§No hard-coded choice) and `pattern/PATTERN-language-table.md`. Not covered; finding F4.
5. **`LoadRefuseRaw` becomes `LoadLaunchGuards`.**
   - Callers in both engines, `gateslot/doc.go`, `claudeengine/doc.go`: covered.
   - Tests: the fallback is exercised by the engine Prepare rows `ScopelessGateKey…`, and the codex row now asserts the go language. Covered.
6. **New `script_interpreters` key in the language table.** Parser, `languages.yaml` (every row), `langtable_test` refusal row, `docs/languages.md`: covered.
7. **`shuttleengine.Config.Language`.** Filled by claudeengine. Seen by the envkit seam walk through `WebsterDeps.ShuttleCfg`, and `nilLegal` has a new entry for it. Covered.
8. **New limit in `loom-fragment-run-limits.md`.** The fragment is included whole by the stencils that include it (`burlerengine/template_test.go:149` renders it with no count of its bullets). It carries the board entry's limit and who acts in the run's place. Covered.
9. **Commit messages.** No `Pattern-Departure:` trailer, so none of findings F1 or F4 is excused. Nothing else to judge.

**Findings**

- **F1 — BLOCKING, consistency.** `internal/shellguard/rows.go:656`: `Rows` reads the package-level `langtable.Shipped()` instead of being handed the shipped table.
  - Breaks `PATTERN-language-table`: "A site that reads every row in every hub, such as the shell guard…, is handed the shipped table at its call", and "No decision site reads a package-level table, so a test hands a consumer a table it parsed itself".
  - Evidence: `pattern/PATTERN-language-table.md` §The table; `internal/shellguard/rows.go:656`.
- **F2 — MEDIUM, consistency.** The python guard's texts promise a way forward that no longer works for a run session in a hub that isn't Python.
  - `pythonRefusal` (`internal/shellguard/rows.go:90`) tells the session to ask for `shuttle.deny_python: false`. The template comment (`internal/shuttleengine/template.yaml:14`) says to "turn it off for a hub whose work needs Python, such as … OCR". `docs/overview.md:967` says it is "switchable off".
  - In a Go hub the `foreign-script` row still refuses `python3` to every run session after that switch is off.
  - With the template default `deny_python: true`, both refusals reach a Go-hub run session together.
  - `_lym/landing/summary.md` (Design decisions) claims that advice "now reaches only interactive sessions and Python hubs". The code doesn't bear that out: the python row is installed in every run, and its notice is announced whenever `DenyPython` is true (`settings.go` `shellSwitchAnnounced`; codex `switchAnnounced`).
- **F3 — MEDIUM, consistency.** `docs/overview.md:966-972` (Claude's guardrails) and `docs/overview.md:1006` (Codex's installed rows) enumerate the shell guard rows with their install conditions, but leave out the new `foreign-script` row and its non-interactive condition. The doc that describes this kind of change did not land in the same diff.
- **F4 — BLOCKING, design.** `internal/shellguard/foreignscript.go:14`: `unrowedScriptInterpreters = {"perl","ruby","php"}` hard-codes language facts outside `internal/langtable`.
  - Breaks `PATTERN-code-conventions` §No hard-coded choice: "no code path branches on a language literal outside it. A new language is a new row… An existing literal … never adds another".
  - A future ruby row could not lift `ruby` for its own hub without an edit to shellguard.
  - Evidence: `pattern/PATTERN-code-conventions.md`; `internal/shellguard/foreignscript.go:14`.

**Tool calls**

1. Grep of docs, rule docs and stencils for `deny_python` and the switch names, and for files naming `script_interpreters`: my context held no docs beyond the diff.
2. Read of `docs/overview.md` 960-972 and 1004-1008, `docs/python-hub.md`, and the engine and shellguard `doc.go` row lists: to check whether those row enumerations were updated.
3. Grep for readers of `loom-fragment-run-limits`, plus the `template.yaml` `deny_python` line: to find what reads the changed stencil.
4. Read of the run-limits mentions in `boardcli/doc.go` and `burlerengine/template_test.go`: to confirm none counts or quotes the fragment's bullets.

I created no throwaway repository.
