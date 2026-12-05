---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/failurereport.go#runKeyLints
    summary: A gate key's comments step, and lym loom lint-comments, now pass silently with no file read under any row without Go extras, the template default scoper none included, so a Go repository that kept the default loses its comment lint with no line saying so
    fix: "In internal/gatecli/failurereport.go runKeyLints, in the branch where names holds gateslot.LintComments, print one stderr line through printLine when len(commentExtensions) == 0, e.g. fmt.Sprintf(\"gate test: --gate %q lists the comments lint, but the hub's language row takes no Go gate extras, so it read no file\", request.gate); name no config key in it, or render one through configengine's key-name helper per PATTERN-config-key-names. In internal/loomcli/lintcomments.go, when extensions is empty, add a field to the output.Ok envelope map, e.g. \"linted\": \"no file: the hub's language row takes no Go gate extras, or the worktree has no gate config\", so the verb's clean answer says it checked nothing. Update the runKeyLints and lintCommentsCmd doc comments and the verb's Long help to state the line and the field."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:53
    summary: The goal asks that each go-kind exemption be reached only when its kind is chosen so a python or C# hub never reaches it; the diff finds four sites reached without their kind and keeps all four, deferring them to a follow-up note the record does not license
    fix: "The parent picks one of two. (a) Accept the deferral: the record gains the call that the goal's go-kind bullet ends at the check and its report, and the change description keeps its section as written. (b) Build it: gate each of the four sites on the row's kind, namely planparser.CheckExportName as reached from internal/partsparser/check.go:200, unitDir in internal/planparser/targetdirs.go as reached through planparser.CardTargetDirs from internal/batcher/dag.go:186 and internal/batcher/estimate.go:368, classifyAmbiguity in internal/planglyph/buildenv.go, and impactset.HoldsTierTest and TestsUseLymBinary; then drop the summary's follow-up-note sentence."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:87
    summary: The Merge danger section calls the door two-way, yet the diff changes what a gate key's comments lint step does on every hub whose row takes no Go extras, the template default scoper none included, which the rubric counts as a change of what a config setting means
    fix: "In _lym/landing/summary.md, set the line to **Door:** one-way, and under What changes, in the Comment lint part, add one sentence: a hub whose gate.scoper names a row without Go's gate extras, the template default none included, no longer has its keys' comments step read any file. Keep **Blast radius:** gate."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/config_test.go#TestConfig_LanguageRowReads
    summary: No test pins the row-to-extensions mapping of gateslot.Config.CommentLintExtensions; every caller's test stubs [".go"], so the comment lint going silently off on the go row, or reading another row's files as Go source, fails no test
    fix: "In TestConfig_LanguageRowReads, add a wantCommentExtensions []string column and assert slices.Equal(cfg.CommentLintExtensions(), tt.wantCommentExtensions) beside the GoExtras assertion; set it to []string{\".go\"} for the go row and nil for no-such-row, and add a python row (wantRedFirst langtable.RedFirstNone, wantExtras false, wantCommentExtensions nil). Update the test's doc comment to name the comment lint extensions. Unverified: that the test file already imports slices."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/verify.go:281
    summary: cardHint now returns a gate config read error, which makes runVerify abort before it writes the verify-failure report, where the webster twin degrades to no hint and the old go.mod read could not fail
    fix: "In internal/weaverengine/verify.go cardHint, on a GateConfig error pass an empty module path to runplan.CardHint instead of returning the error, as internal/websterengine/verifygate.go's modulePath seam does, and state in cardHint's doc comment that an unreadable gate config gives no module path."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: internal/langtable/literalscan_enforcement_test.go:44
    summary: The impactset exemption's Why says it holds the go.mod read it gates on the go-packages kind, but impactset.ModulePath is also read ungated from gatecli's runModules, narrowToPackages and goModuleOf, reached under a go-json tier counter or the go kinds rather than the row
    fix: "Reword the internal/impactset/ entry's Why to name both reads, e.g. \"implements the go-packages scope kind, and the go.mod reads of the go kinds and the go-json tier counter\". In _lym/landing/summary.md, where it says the Go-only callers call impactset.ModulePath directly, add that the budget re-run and the empty-tier check are reached only under a go-json tier counter."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1477
    summary: docs/overview.md's lint-comments paragraph, the Lint steps section of internal/gatecli/doc.go and the lints comment of internal/gateslot/template.yaml still describe the comment lint as reading every hub's comments, while the verb's help now says it reads files only on a hub whose row takes Go's gate extras
    fix: "Add one clause to docs/overview.md:1477-1479, to the comments sentence of internal/gatecli/doc.go's Lint steps section (about line 630) and to the comments description at internal/gateslot/template.yaml:32: it reads the source files of a hub whose language row takes Go's gate extras, and none on any other hub."
---

### [MEDIUM] Comment lint passes silently on a row without Go extras

**Location:** `internal/gatecli/failurereport.go#runKeyLints`, with `internal/loomcli/lintcomments.go:52-57`

**Issue:** `CommentLintExtensions` returns nil for every row whose extras kind is `none`, and `commentlint.Lint` then reads nothing and reports a clean pass.
The template's default is `scoper: none` (`internal/gateslot/template.yaml:53`), and its `card` key lists `lints: [comments, pattern]` (`template.yaml:38`).
A Go repository that never set `gate.scoper` linted its comments before this change and now passes the step with no line saying it checked nothing.
`runKeyLints` already prints a line for a key that lists no comments step, so a listed step that reads nothing deserves one too.
`lym loom lint-comments` likewise answers a bare ok envelope.

### [MEDIUM] Go-kind sites reached outside their kind are deferred, not built

**Location:** `_lym/landing/summary.md:53`

**Issue:** The goal's last check bullet asks that each go-kind exemption be reached only when its kind is chosen, "so a python or C# hub never reaches it".
The change description names four sites a hub reaches without the go kind and keeps them as follow-up note `go-kind-literal-reach`.
The fork read the reach: `internal/partsparser/check.go:200` calls `planparser.CheckExportName` with no kind check, and `internal/batcher/dag.go:186` and `estimate.go:368` reach `unitDir` through `CardTargetDirs`.
Whether the goal ends at the check and its report, or asks for the gating, is the parent's call, not the fixer's.

### [MEDIUM] Merge danger calls a two-way door over a changed gate step

**Location:** `_lym/landing/summary.md:87`

**Issue:** The rubric treats a `two-way` call as a finding when the diff changes what a config setting means.
After this diff, `gate.gates.<key>.lints: [comments]` reads no file on any hub whose `gate.scoper` row takes no Go extras.
That is a different effect for the same hub setting, and the description does not name it.

### [LOW] CommentLintExtensions has no row-level test

**Location:** `internal/gateslot/config_test.go#TestConfig_LanguageRowReads`

**Issue:** `TestConfig_LanguageRowReads` pins `RedFirstMode` and `GoExtras` per row but not the new method.
The loomshed, loomcli and envkit callers all stub `[".go"]`, so none of them goes through the row.
The method decides whether the verify gate's comment lint runs at all, and a column in the existing table covers it.

### [LOW] Weaver card hint aborts the verify report on a config read error

**Location:** `internal/weaverengine/verify.go:281`

**Issue:** `runVerify` calls `cardHint` at `verify.go:222` and returns its error before `WriteVerifyGateReport`.
The old `readModulePath` could not fail.
The new `GateConfig` read can fail, for example after a gate.yaml edit mid-run, and its failure loses the failure report.
The webster seam (`internal/websterengine/verifygate.go:297-300`) returns `""` instead.

### [LOW] The impactset exemption's Why overstates its gating

**Location:** `internal/langtable/literalscan_enforcement_test.go:44`

**Issue:** `runModules` (`internal/gatecli/tierrun.go:959`), `narrowToPackages` (`budget.go:338`) and `goModuleOf` (`gomodule.go:144`) call the ungated `impactset.ModulePath`.
The first two are reached only when a go-json counter reports counts (`tierrun.go:448`, `budget.go:219`; the pytest and vstest counters return nil).
That keeps them off a python or C# hub in practice, but the gate is the tier's counter, not the row the Why names.

### [LOW] Docs still describe the comment lint as reading every hub

**Location:** `docs/overview.md:1477`

**Issue:** `docs/overview.md:1477-1479` and `internal/gatecli/doc.go:629-632` describe the lint without the row gating that `lintcomments.go`'s Long help now states.
`internal/gateslot/template.yaml:32` describes the `comments` lint step the same way.

## Rejected

- The correctness lens's walk of `HubModulePath`, `ModulePath`, `changedSourceFiles`, `NewTracer`, `tierFailedRun` and the loomshed lint branch found each correct; those entries are no findings.
- The `runlevel_git_test.go` scoper change from `none` to `go` is a fixture the row-gated card hint forces, not a loosened check.
- The removed `TestReadModulePath` is no loosened check: `TestHubModulePath`'s go rows assert the same go.mod text and the missing-file case.
- The `webstercli` parity test passing a nil comment extension source changes nothing: it passes a nil merge base, so the gate's lint branch never runs there.
- The tests lens rated the missing `CommentLintExtensions` test MEDIUM; it is lowered to LOW (F4), since a silent lint skip lands no wrong code, data or record, and the rubric reserves MEDIUM for those.
