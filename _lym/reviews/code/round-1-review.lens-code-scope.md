```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** The record is a decision record alone with no `Added after Discussion` entries, so the decisions are the three goal points under `## Change`:
- **G1:** add the limit to `loom-fragment-run-limits.md`, with who acts in the run's place.
- **G2:** `internal/shellguard` refuses a run session an interpreter of a language the repository does not use. The language is read by lym code from the scoper or project rows, and the refusal names the way forward.
- **G3:** fold the proof into an existing shellguard table test as rows, with no new test function.

**Per change:**
- **C1** (`contracts/stencils/loom/loom-fragment-run-limits.md`): the new limit bullet and the header comment line. Traces to G1; it also carries the goal's record-files sentence. Commit cb8b0 changes the record path from `_bolt/.lym/...` to `.lym/...`, which keeps the same intent.
- **C2** (langtable `script_interpreters`): the field in `langtable.go:370-376`, `interpreterPattern` with the `Parse` refusal at `langtable.go:690-781`, the `languages.yaml` values, and the `docs/languages.md` lines. Traces to G2, as the data the guard reads. The doc lines are forced.
- **C3** (shellguard): `foreignscript.go`, the `Rows` fourth argument, `SwitchDenyForeignScripts`, the `doc.go` paragraph, and the `init` check over every shipped row. Traces to G2.
- **C4** (`gateslot.LoadLaunchGuards`, replacing `LoadRefuseRaw`, with its `doc.go` line). Traces to G2: lym code reads the language from `gate.scoper`.
- **C5** (engine wiring): claudeengine `Prepare`, `settings.go`, `manifest.go` and `doc.go`; codexengine `Prepare`, `guards.go` and `manifest.go`; `shuttleengine.Config.Language`. Traces to G2, delivering the row to run sessions on every engine.
- **C6** (callers updated for the new `Rows` signature): `cmd/lym/norecoverydeny_test.go`, `orchcli/denypython_integration_test.go`, `shuttleparity/seats_test.go`, the engine test helpers, and the engine `Prepare` test expectations (13 to 14 rows, and the `goLanguage` input). Forced by C3, C4 and C5.
- **C7** (new rows in the existing `TestRows_PatternsDenyAndAllow` table and its separator list in `rows_integration_test.go`, plus `sampleLanguage` in `rows_test.go`). Traces to G3. The diff adds no new `func Test`.
- **C8** (langtable parser-test refusal row in `langtable_test.go`). Forced by C2's new parse refusal, and it is a row, not a function.
- **C9** (the `nilLegal` entry `WebsterDeps.ShuttleCfg.Language` in `internal/testkit/envkit/envkit.go`). Forced by C5's new `Config` field, which the seam walk reaches.

**Per decision:**
- **G1:** C1.
- **G2:** C2, C3, C4 and C5. Only the scoper row is read. No per-project language row exists in langtable or gateslot, so "project rows" has nothing more to build.
- **G3:** C7, with C8 as a forced row.

No change traces to no decision, and every decision is built.

**Findings:**

1. **LOW, scope, `internal/shellguard/foreignscript.go:12-14` (`unrowedScriptInterpreters`).** The diff refuses `perl`, `ruby` and `php` in every hub, whatever the repository uses. The entry licenses refusing only a language the repository does not use, "read from what lym already knows of it". These three come from a fixed list in shellguard, not from lym's knowledge of the repository. So a hub on the `none` scoper whose repository is written in one of them gets its own language refused, which the entry does not license. Evidence: `foreignscript.go:14` (`var unrowedScriptInterpreters = []string{"perl", "ruby", "php"}`) and `foreignScriptInterpreters` appending them unconditionally at `foreignscript.go:32`, set against the decision record's `## Change`, second bullet.

Tool calls: none; the inherited context held every file this lens needed. I created no throwaway repository.
