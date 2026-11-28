```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list what calls, reads, asserts or describes it, and whether the diff leaves any of it wrong.

**Per change: the set found, covered or not**

1. **`batcher.Active` replaced by `Named(dirs, name, chooser)` and `LoadProfiles`.**
   Callers: `loomcli/wiring.go:691,831,834`, `loomshed/webster.go:106`, `loomshed/weaver.go:92`, `webstercli/wiring.go:142,316`, configreg `CheckLoad`, and the configsync test. All covered.
   Comments and docs that still describe the old "active batchifier" are left stale: see F3.
2. **`batcher.active` retired, with `RetiredKeys`, `RetiredWayForward` and a load refusal in any layer.**
   Readers: `configengine.ValidateLocal` (category None, so the key is admitted), `configreg.refuseRetiredKeys`, preflight's `ErrRetiredKey` branch, and the webstercli `configLoadError` `ErrRetiredKey` branch. All covered.
   `PATTERN-config-layers` asks a meaning change to ship a reinterpretation; `RetireActive` is registered in configreg (`configreg.go:149`). Covered.
3. **`batch_profile` added to `webster.yaml` and `weaver.yaml`.**
   Both `Categories` maps classify it as `CategoryNone`. The engine config tests, `docs/overview.md`, the implementer and webster specs, and the webster master stencil are all updated. Covered.
   The module names `"webster"` and `"weaver"` are restated as literals outside their engines: see F1.
4. **Stuck reason prefix and way forward changed in loomshed and preflightshed.**
   Readers: `loomrecipe/resume_test.go` (prefix), `loomshed/gates_test.go` (text), and `preflight_test` (which uses the variable itself). Covered.
5. **webstercli refusal when `batch_profile` names no profile.**
   It goes through `configLoadError("batcher.yaml", …)`, whose way forward names only `batcher.yaml`: see F2.
6. **Weaver ladder becomes `haiku[medium]`, `sonnet[medium]`, `opus[high]`.**
   `modelspec` holds the haiku alias (`registry.go:22`, `template.yaml:25`), and the test registries in shedrecipe and weaverengine gained it. No spec or doc names the old rungs; only the research reports do, and those are measurement reports. Covered.
7. **Template change: `active` removed from batcher's template.**
   The batcher tests now assert the key's absence. The comment in `doc.go` is updated. Covered.
8. **Commit messages and trailers.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers exist, and none are needed. No assertion was loosened: the removed `ErrInvalid` check moved into `assertLoadError`.
   **Declared PATTERN changes:** the directive declares none.
   **Stencil wording:** the webster master stencil only swaps the key name and keeps its rules.

**Findings**

- **F1.** Severity: BLOCKING, because it violates a listed constraint. The handler may weigh that the literal module names predate this diff. Class: consistency.
  - Location: `internal/preflightshed/preflight.go:100-102` and `internal/batcher/keynames.go:795-798`.
  - Summary: `PATTERN-code-conventions` ("one named constant") and `PATTERN-config-key-names` ("from named constants") are broken. The module names `webster` and `weaver` are restated as literals in preflightshed's way forward, and again as new constants `websterModule`/`weaverModule` in batcher. Each engine already declares its own `configModule` and exports `BatchProfileKeyName()`, which preflightshed could call, as loomshed and loomcli do.
  - Evidence: `preflight.go:101`, `batcher/keynames.go:13-17`, `websterengine/keynames.go:8`, `weaverengine/keynames.go:8`.
- **F2.** Severity: MEDIUM. Class: design.
  - Location: `internal/webstercli/wiring.go:142,316`, through `configLoadError` (`wiring.go:407-408`).
  - Summary: when `webster.batch_profile` names no profile, the refusal's way forward is "fix batcher.yaml under _lym/config", but the fault may sit in `webster.yaml`. The loomshed and preflight reasons name the implementer key; the webstercli one does not.
  - Evidence: `wiring.go:408` and the `verbs_test.go` row asserting `"way forward: fix batcher.yaml under _lym/config"` for a bad `batch_profile`.
- **F3.** Severity: LOW. Class: consistency.
  - Location: the comments and help text that still describe one "active batchifier" or "active profile":
    - `internal/webstercli/validate.go:17,166,287`; the `--batches` flag help is user-facing.
    - `internal/websterengine/partition.go:2,44,47`, `rebaseline.go:200`, `runlevel.go:116,500`, `doc.go:104`.
    - `internal/loomcli/wiring.go:373`.
    - `internal/batcher/identity.go:10` ("whatever profile is active").
    - `internal/batcher/doc.go:4` ("a standalone step webster consumes"; weaver consumes it too now).
    - `internal/preflightshed/doc.go:21` (says the check "loads `batcher.yaml`", but it now also loads `weaver.yaml` and resolves both implementers' profiles).
  - Summary: these describe the retired single-key design, which focus item 5 asks to remove.
  - Evidence: the grep output for these lines.

Outside my lens, for other lenses or the handler:
- The preflight closure reports a `weaver.yaml` load failure under the batchifier prefix with a `batcher.yaml` way forward (`loomcli/wiring.go:827-829`).
- The change description's Merge-danger blast radius names only "batcher", though the diff also changes the webster and weaver templates, the Weaver ladder and the loom preflight.

Tool calls:
1. Repo-wide grep for leftover `batcher.active`/active-batchifier wording: the manifest's search covered only non-test Go files and a few doc globs, not specs, plugins, sandbox or tests.
2. Grep of the specs and the preflightshed, loomshed and shedrecipe package docs for batching and ladder statements: those specs and docs were not in the manifest.
3. Grep of `docs/overview.md` for a weaver ladder line, and read of `preflightshed/doc.go:18-26` and `batcher/identity.go:10`: to confirm the overview's weaver entry and the preflight doc wording, which my context lacked.
