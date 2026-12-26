```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for everything the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **New row `No-Change-Check` / `NameNoChangeCheck`: covered.**
   - Recipe edges and header are updated, as are the interrupt policy and the `loomshed` doc.
   - `docs/overview.md:2264` holds the only prose list of the darn tail, and it is updated. Line 2261 is the tapestry tail and line 1980 is sampler, so neither is affected.
   - The timing phase map and its test list, the entry-number and routing tables, and the checklist render test are updated.
   - `OperatorWaitRows` and the consumers of `NamePRReview` in `dobbywaits.go` and `viewcli/runs.go` name `PR-Review` itself, not its predecessor, so they are not affected.
2. **New engine `NoChangeCheck`: covered.**
   - The registry, `TestNames`, the conformance entry, `wantDarnProducerTable` and the engine-set literal are updated.
   - `LoomBuildEngines` lists build rows only, so it is not affected.
3. **New `Env.TaskChangedPaths`: covered.**
   - `wireDarn`, both `intentionallyNil` maps, `darnSeams`, `envkit.FullEnv` and the `shedrecipe` fixture are updated.
   - PATTERN-shed-recipe-registry says a row never gets its own `Env` field. That rule is about setting values. This is an injected reader, as `DossierFile` and `RaddleFile` already are, and the switch goes through `entry_gate`. No finding.
4. **New key `darn.no_change`: covered, bar finding 1.**
   - The template, `ConfigSpec`, struct, `darnengine` doc and `TestModules_EveryTemplateKeyClassified` are updated.
   - The other reader of the same config is the writer's prompt, `reportPassage`, which finding 1 covers.
5. **Changed profile `evaluation`: covered.**
   - Its template comment, `runprofile/doc.go` and `TestTemplateDarnOnlyProfiles` are updated.
   - The `EvaluationProfile` comment (`runprofile.go:76-78`), `docs/overview.md:754`, `board-entry-types-spec.md:65`, `board-policy-goal-spec.md:77,96` and `role-triage.md:17` all stay true.
   - `board-policy-evaluation-spec.md` stays true too. It does not mention the halt, but it states nothing false.
6. **`taskChangedPaths` moved out of `dossierFileDeps`: covered.** The Dossier-File behaviour is unchanged, and the `wireDarn` doc is updated.
7. **`TestNewDarn_Routing` widened: body covered, file header not.** See finding 2.
8. **Rule documents and commit message: covered.**
   - No PATTERN change is declared, and no entry or background file lists darn's rows or settings.
   - The commit message makes no measured or agreement claim, and carries no trailer that needs judging.
   - No stencil changed.

**Findings**

1. **LOW, `design`, `internal/runprofile/template.yaml:122` (profile `evaluation`)**
   - **Summary:** The profile sets `no_change` but leaves `report_dir` to the hub, so on a hub whose `darn.yaml` sets `report_dir` the prompt asks for a commit that the new row then halts.
   - **Evidence:** `internal/darnengine/spec.go:320` adds the report passage whenever `ReportDir` is set and `Dossier` is off. `contracts/stencils/darn/darn-fragment-report.md` tells the writer to commit the report on the task branch. `internal/boardengine/goalround.go` labels the evaluation `research`, so the follow-up-note instruction applies too.
   - **Why LOW:** The template default is `""`, and `contracts/specs/board-policy-evaluation-spec.md:21-23` says its own "commit nothing" rule wins over an instruction to commit. A halt needs both a hub-wide `report_dir` and a writer that follows the wrong text.
   - **Fix:** Set `report_dir: ""` in the profile's darn block and in its row of `TestTemplateDarnOnlyProfiles`.
2. **NIT, `consistency`, `internal/loomrecipe/darnrecipe_test.go:1-3`**
   - **Summary:** The file header lists what the file covers, and it does not name the No-Change-Check verdicts that `TestNewDarn_Routing` now drives.
   - **Evidence:** The header names routing, the shared perch, the verify budget and the review budget. The diff adds `check.Call` assertions on an unchanged and a changed branch.
   - **Fix:** Name the check in the header.

**Tool calls: 3**

- Grep for other row and engine lists across docs, contracts, plugins and code. My context held the `Dossier-File` hits but not lists that name only its neighbours.
- `docs/overview.md:3005-3050`, a grep for profile and darn-setting docs, and the header of `darnrecipe_test.go`. My context held only two spans of the overview and the diff's hunks of that test.
- Grep for text about evaluation runs in the overview, orchestrator roles, stencils and `boardengine`, plus `runprofile.go:60-82`. My context held only single matching lines of these.

I created no throwaway repository.
