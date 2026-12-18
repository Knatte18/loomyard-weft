---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/area-trial-sandboxes-round-3.md:8
    summary: The change acts on the study's drift-defer finding but updates neither the study's preamble outcome nor its index entry, as PATTERN-research-preamble requires.
    fix: "In docs/research/area-trial-sandboxes-round-3.md, add a clause to the preamble's `outcome` (lines 8-13), before `nothing has yet acted on the other findings;`, matching the earlier clauses, such as `the orch of a hub that lists a sandbox hub may now defer a run's drift baseline there, on the host and through the strand broker;`. Add the same clause at the same place in the study's index entry in docs/research/README.md (the `Outcome:` lines at 400-405)."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelconfig/template.yaml:5
    summary: The shipped comment on sandbox_hubs says only the hub's run sessions gain the listed rights, and omits that the hub's orch may now defer a run's drift baseline there.
    fix: "Extend the comment above `sandbox_hubs:` in internal/creelconfig/template.yaml so it ends with `..., and defer a run's drift baseline, which the hub's orch, numbered or not, may also do`."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/sandboxhub/sandboxhub.go:30
    summary: The doc comments of permits (line 30) and mayWrite (line 68) are written in terms of another named symbol, Permits and RunMayWrite, which breaks the repository's self-contained comment rule.
    fix: "In internal/sandboxhub/sandboxhub.go, rewrite the doc comment of `permits` so it states its own contract, such as `permits reports whether strandName may write target as a sandbox: a session with a task slug, or with orchAdmitted also an orch, numbered or not, of a hub whose list names target, never its own hub.`. Rewrite the comment of `mayWrite` the same way, such as `mayWrite reports whether strandName may write the hub at hubPath as a sandbox, with orchAdmitted also admitting an orch of the owning hub.`."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/strandbroker/doc.go:60
    summary: Three docs say a sandbox request is admitted only from a task strand or run session, then admit an orchestrator in the next sentence, so the word only is now false as written.
    fix: "Drop `only` from the opening sentence, or fold the orch exception into it: in internal/strandbroker/doc.go:60, in pattern/PATTERN-strand-broker.md:81 (`It is admitted only for a task strand ...`) and in internal/sandboxhub/doc.go:27 (`The judge admits a request only for a run session ...`)."
  - id: F5
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/strandbroker/decidesandbox.go:25
    summary: An orchestrator's sandbox request with no sandbox field is refused under RuleCaller as a wrong row, where a non-orch caller gets the RuleRequest refusal that the request carries no row.
    fix: "In sandboxCallerScope, refuse an orchestrator under RuleCaller only when `req.Sandbox != nil && !sandboxhub.OrchMaySend(req.Sandbox.Row)`, so a request with no sandbox field reaches decideSandbox's RuleRequest refusal as it does for every other caller."
---

### [BLOCKING] The source study's preamble and index entry are not updated

**Location:** `docs/research/area-trial-sandboxes-round-3.md:8`

**Issue:** The task was filed from this study's finding at lines 230-232, which says `lym drift defer` is refused to every caller but the run's own orch and the operator's shell, and ends with `Filed as \`drift-defer-parent-only\``.
The diff acts on that finding.
`PATTERN-research-preamble` says a change that acts on a study updates its preamble and index entry in the same change.
The preamble's `outcome` and the `docs/research/README.md` entry still end with "nothing has yet acted on the other findings".
Earlier commits that acted on this study, such as `8f35ed38e`, `1886d6e76` and `42fdabfad`, each added a clause.
Every violation of a listed constraint is BLOCKING.

### [LOW] The creel.sandbox_hubs template comment understates the grant

**Location:** `internal/creelconfig/template.yaml:5`

**Issue:** The shipped comment says listing a hub lets "this hub's run sessions" write config, create tasks, pause, resume, revive and defer.
After this change the listing hub's orch may also defer.
An operator who reads the template before listing a hub sees less than the grant now admits.

### [LOW] permits and mayWrite are documented in terms of other symbols

**Location:** `internal/sandboxhub/sandboxhub.go:30`

**Issue:** `// permits reports Permits, and with orchAdmitted ...` and `// mayWrite reports RunMayWrite, and with orchAdmitted ...` describe each function through another named symbol.
The repository's comment convention (scribe) requires a doc comment that is correct to a reader who knows no other named symbol.
These two comments are not.

### [NIT] The "only a task strand" sentences now contradict the next sentence

**Location:** `internal/strandbroker/doc.go:60`

**Issue:** `internal/strandbroker/doc.go:60`, `pattern/PATTERN-strand-broker.md:81` and `internal/sandboxhub/doc.go:27` each keep "admitted only for/from a task strand" or "only for a run session".
Each then adds an orchestrator admission in the next sentence.
A reader stopping at the first sentence gets the old rule.

### [NIT] An orch's request with no sandbox field gets the wrong refusal

**Location:** `internal/strandbroker/decidesandbox.go:25`

**Issue:** `orch && (req.Sandbox == nil || !OrchMaySend(...))` refuses a request with no row as a wrong row for an orchestrator, under `RuleCaller`.
Every other caller gets `decideSandbox`'s `RuleRequest` "the sandbox request carries no row".
Only a malformed wire request reaches this path, since `SandboxRequestOf` always fills the field.

## Focus answers

- Role matching: `sessionAdmitted` uses `agentname.MatchesRole`, which admits `orch` and `orch-N` for a canonical N of 2 or more.
  It refuses `orch-1`, `orch-02`, `orch-`, `orchestra` and every non-orch role.
  The admission applies only on a row marked `OrchSends`, and only `drift defer` is marked.
- Hub reach: `permits` still reads the caller's own hub's `creel.sandbox_hubs`, refuses an empty target and the caller's own hub, and requires the target in that list.
  `mayWrite` still requires the machine record's one hub at `hubPath`.
  The broker places the caller by its pane, so an orch of another hub is refused by placement.
- Host and broker agree for a prime orch: both admit `drift defer` and refuse every other row.
  The broker refuses a non-orch prime strand by its worktree's empty slug, and the host refuses it by its name's empty slug.
  A task-worktree orch keeps every row on the host but only `drift defer` on the broker; the change description states this as an existing difference that the change narrows.
- Scope: `RunMayWrite` and `Permits` keep run-session-only behaviour for their board and tender callers; `drift amend` is unchanged.
  The other broker verbs still match only the exact `orch` role.
- Tests: `TestJudge`, `TestRunMayWrite` and `TestDecide` cover admission of `orch` and `orch-2`, refusal of another row, refusal of a non-orch prime strand and refusal on an unlisted hub.
  The `orch-1` and `orchestra` edge cases are held by `MatchesRole`'s own tests, so they need no row here under the test-economy rule.
  The changed tests still assert what their names and doc comments say.
- Docs: they match the code, apart from F1, F2 and F4.

## Rejected

- Blast radius `sandboxhub` against the strandbroker and driftcli changes: the broker change is confined to sandbox requests, and the `newCallerScope` split keeps the other verbs' behaviour, so one word naming the sandbox permit covers what a wrong change breaks.
- The `TestRunMayWrite` name now also drives `MayDefer`: its doc comment states both decisions, and adding rows to the existing table is what the test-economy rule asks for.
