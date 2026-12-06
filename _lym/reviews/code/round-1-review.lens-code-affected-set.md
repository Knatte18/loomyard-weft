```yaml
lens: code-affected-set
outcome: reported
```

I checked everything outside the touched lines that the diff's changes force. Two files grow past their file-length ratchet entries, and one spec row was left stale.

**Per change, the set I found:**
- **`CheckExportName(language, handle)`**
  - Callers: `partsparser/check.go:202`. Covered.
  - Tests: `exportname_test.go`. Covered.
  - Docs: `partsparser/doc.go`. Covered.
  - Spec: `contracts/specs/loom-parts-spec.md:100` still says exports are judged "under the plan format's default language". Not covered (F3).
  - `_bolt` spec `loom-plan-csharp-spec.md:82` describes the `.go` file-unit rule for csharp plans. It is consistent with the new behaviour.
- **`partsparser.Check` / `Validate` gain `language`**
  - Callers: `loomcli/validate.go:458`, `loomshed/partcheck.go:34`. Covered.
  - Tests: `check_test.go`, `partcheck_test.go`. Covered.
  - Docs: `partsparser/doc.go`. Covered.
- **`loomshed.NewPartsGate` gains `language`**
  - Callers: `shedrecipe/entries_gate.go:262`, which reads the new `Env.HubLanguage`, set at `loomcli/wiring.go:1003`. Covered.
  - Tests: `partcheck_test.go`. Covered.
- **`shedrecipe.Env.HubLanguage`**
  - Writer: `loomcli/wiring.go`. Reader: `entries_gate.go`. Covered.
- **`targetDir` / `unitDir` / `TargetDir.NamesGo`**
  - Readers of `CardTargetDirs`: `batcher/dag.go:186`, `batcher/estimate.go:368`, `planparser/verifypackage.go:89`.
  - The `verifypackage.go` reader uses only `Dir`/`DeleteOnly`. The batcher readers take no `NamesGo` read in the grep.
  - Test: `targetdirs_test.go`. Covered.
- **`classifyAmbiguity` / `partitionedAnswers` / `resolveVerdict` gain `goSource`**
  - Every caller passes `plan.GoToolchain()`: `create.go`, `handle.go`, `donecheck.go`, `resolve.go`, `plangate.go`, `deleteorder.go`. `index.go` passes `candidatesGoSource`. Covered.
  - Docs: `planglyph/doc.go`. Covered.
- **`planparser.GoToolchainAlphabet` (new)**
  - Caller: `planglyph/index.go:170`. Test: `planlanguage_test.go`. Covered.
- **`gatecli` `tierTestsUnread` / `readsTierTests` / `needsPrebuiltLym(run, request)`**
  - Callers: `copies.go:66`, `farmattempt.go:287`, `tierrun.go:747`. Covered.
  - `{test_targets}` sites: `tierrun.go:772`, `farmattempt.go:261`. Covered.
  - `testRequest` builders: `cli.go:120`, `rungate.go:28`, `redfirst.go:119`. All reach `runTest`, which sets the field at `run.go:122`. Covered.
  - `gatecli/doc.go`: covered.
  - `gateslot/template.yaml:15` still describes `{test_targets}` as always narrowed. Partly covered (F4).
  - `research/.../gate-fixed-cost-2026-11-27/report.md:126` is a measurement report, so it is exempt.
- **Lines added to files over the length cap**
  - `internal/gatecli/tierrun.go` and `internal/loomcli/wiring.go` grow past their ratchet entries. Not covered (F1, F2).
- **Commit messages and departures**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers appear in the range.
  - The change to `test_integration_test.go` only switches the subtest's hub to the Go row. It removes no assertion.

**Findings:**

- **F1 — BLOCKING — design — `internal/gatecli/tierrun.go`**
  - Summary: the diff grows a ratcheted file. It goes from 1089 to 1091 lines, but `PATTERN-file-length` says a listed file may only shrink.
  - Evidence: `cmd/lym/filelength_test.go:42` (`"internal/gatecli/tierrun.go": 1089`). `wc -l` gives 1091 now and 1089 at the base.
  - The two added lines are the `needsPrebuiltLym` and `runInvocations` doc-comment splits.
  - Fix: net out the added lines, for example by not splitting those doc lines.
- **F2 — BLOCKING — design — `internal/loomcli/wiring.go`**
  - Summary: the diff grows a ratcheted file. It goes from 1668 to 1671 lines, which breaks `PATTERN-file-length`.
  - Evidence: `cmd/lym/filelength_test.go:48` (`"internal/loomcli/wiring.go": 1668`). `wc -l` gives 1671 now and 1668 at the base.
  - The added lines are the `hubLanguage` variable, its assignment and the `HubLanguage` field.
  - Fix: offset the added lines within the file.
- **F3 — MEDIUM — consistency — `contracts/specs/loom-parts-spec.md:100`**
  - Summary: the `handle-malformed` row still says a file-unit export is judged "under the plan format's default language". The parts check now judges it under the hub's language row, and the file-unit rule applies only under the go plan kind.
  - Evidence: `contracts/specs/loom-parts-spec.md:100`, against `planparser/exportname.go:16-19` and `loomcli/validate.go:445-458`.
  - Fix: reword the row as "with no unit, or under a plan of the go plan kind with a Go file as its unit, judged under the plan language of the hub's language row".
- **F4 — LOW — consistency — `internal/gateslot/template.yaml:15`**
  - Summary: the hub config template says "{test_targets} is {targets} narrowed to the packages holding a test of the tier, for go test". It does not say that under any scope kind but go-packages, `{test_targets}` takes every target.
  - Evidence: `internal/gateslot/template.yaml:15`, against `gatecli/scopekind.go:40-44` and `tierrun.go:772`.
  - Fix: add "only under the go scoper; otherwise every target".

No throwaway repositories were created.

Tool calls:
1. grep for `prebuilt_lym`, `test_targets`, `NamesGo` and `CardTargetDirs` in docs and code: my context lacked the docs and template that describe the changed behaviour, and the target-dir readers.
2. `verifypackage.go` span, `wc -l` of the changed files, and a ratchet grep: my context lacked the `NamesGo`-reader body and the file lengths.
3. Ratchet file entries and base line counts: these confirm F1 and F2, which my context lacked.
4. Head of `filelength_test.go` and its failure logic: confirms the ratchet rule is enforced as "never more".
5. The key-names enforcement test and a spec grep for `handle-malformed`: my context lacked the specs that describe the parts export check.
6. `find` for `loom-parts-spec.md` in this worktree: to check that the stale spec is in this repository, not only in `_bolt`.
