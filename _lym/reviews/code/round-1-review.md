---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gate-slot.md:69
    summary: The new tiers parity bullet is inserted between the pattern pair's bullet and its continuation sentence, so the sentence naming loomshed.NewVerifyGate as the pair's third caller now reads as part of the tiers pair, which NewVerifyGate never calls.
    fix: "In pattern/PATTERN-gate-slot.md, move the line `- A gate key's `tiers` lint step in `lym gate test` and `lym loom lint-tiers`: `tierlint.Lint`.` down one line, so it follows `  The Webster-Burler-Fix round gate (`loomshed.NewVerifyGate`) is the pair's third caller when it is told a merge base.` and that sentence stays directly under the `pattern` bullet's `patternlint.Lint` over `pattern.Headroom` line."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gateslot/config_test.go:336
    summary: Config load now accepts the lint name tiers, but no row loads a key listing it; reverting the LintTiers term in decodeGates fails no test, and every hub that opts in would then be refused.
    fix: "In TestLoadConfig's row \"a key's lints load in order\" (internal/gateslot/config_test.go:336), change the YAML to `lints: [pattern, tiers, comments]` and the expected GateKey's Lints to `[]string{\"pattern\", \"tiers\", \"comments\"}`, so the row pins both the order and the acceptance of tiers."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tierlint/lint.go:171
    summary: Lint skips only paths under a testdata directory, while the landing guard's scankit walk also never enters .git, _lym, .lym, _mill, .scratch, .wiki or _raddle, so the card lint can fail a changed _test.go file there that the whole-tree guard accepts.
    fix: "In internal/tierlint/lint.go, replace underTestdata with a check that skips a path when any of its directories has a name holding `testdata` or is one of `.git`, `_lym`, `.lym`, `_mill`, `.scratch`, `.wiki`, `_raddle`, the names internal/testkit/scankit/scankit.go's skipDirNames holds; keep the set as one named variable in tierlint, since a production package cannot import the testkit package. Update the doc.go sentence on skipped paths to match, and add `_lym/fixture_test.go` holding the bare source to TestLint_ChangedTestFiles's working tree so both rows show it is not a finding."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/linttiers_integration_test.go:164
    summary: No test drives Lint's error return or the lint-tiers verb's error envelope; every Lint call in the new tests succeeds.
    fix: "In TestLintTiersCmd_OverARepository, after the last subtest, add a step that runs lint(\"--base\", \"no-such-revision\") and asserts exit code 1, env.OK false, and that the envelope's error text opens with `loom: lint test tiers in ` and holds `impactset: list the files changed since no-such-revision`."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/gateslot/template.yaml:30
    summary: The diff builds the opt-in tiers step but turns it on nowhere; this repository's hub keeps the landing-only detection the board entry reports until someone adds tiers to gate.gates.card.lints after landing, a step only the change description records.
    fix: Leave the code in place and defer to the run's parent, who either runs `lym config gate` after landing to add tiers to gate.gates.card.lints for this hub, or files a board note for that step; the hub's gate config is not in this repository, so the diff cannot make the change.
---

### [MEDIUM] The tiers parity bullet splits the pattern pair from its third caller

**Location:** `pattern/PATTERN-gate-slot.md:69`

**Issue:** At the base, the sentence "The Webster-Burler-Fix round gate (`loomshed.NewVerifyGate`) is the pair's third caller when it is told a merge base." continues the `pattern` bullet. The diff inserts the `tiers` bullet above it, so as rendered the sentence belongs to the `tiers` pair. `internal/loomshed/verifygate.go:138` calls `patternlint.Lint` and nothing in loomshed imports `tierlint`, so the parity list now states a false caller.

### [MEDIUM] Config acceptance of the tiers lint is untested

**Location:** `internal/gateslot/config_test.go:336`

**Issue:** `decodeGates` gains `&& lint != LintTiers` (`internal/gateslot/config.go:531`). The only row that loads lints successfully lists `pattern, comments`, and `TestRunLints_TierRule` calls `runLints` directly without loading config. Dropping the new term would refuse every opted-in hub's config with no failing test.

### [LOW] The changed-file lint skips fewer directories than the guard it backstops

**Location:** `internal/tierlint/lint.go:171`

**Issue:** `underTestdata` matches scankit's `testdata` rule only. `scankit.skipDir` (`internal/testkit/scankit/scankit.go:35-46`) also skips `.git`, `_lym`, `.lym`, `_mill`, `.scratch`, `.wiki` and `_raddle`. No tracked `_test.go` sits in those directories today, so the gap is latent: a test-file fixture committed under `_lym` or `_raddle` would turn the card gate red while the landing guard passes it.

### [LOW] Lint's error paths have no test

**Location:** `internal/loomcli/linttiers_integration_test.go:164`

**Issue:** `tierlint.Lint` returns the `ChangedPaths` error and a wrapped read error (`internal/tierlint/lint.go:164-166`, `:178-179`), and the verb turns that into an error envelope (`internal/loomcli/linttiers.go:83-85`). The tests drive only successful calls. `runLints`'s shared "could not run" path is covered by an existing `lintFailedRun` row, so the gap is the verb's envelope and Lint's error return.

### [LOW] The step is built but enabled for no hub

**Location:** `internal/gateslot/template.yaml:30`

**Issue:** The board entry asks for the source-scan guard to run before landing. The diff's reason for shipping it opt-in holds: the rule fails any changed test file in a Go repository whose tests do not use `tiergate`. But this repository's hub gets the early check only after a config change the diff cannot make, since `_lym/config` holds no `gate.yaml`. Until that is done, the failure the entry reports can recur. That call belongs to the parent.

## Holistic notes

- Fasit: the entry asks whether source-scan guards should run in the batch gate, at least over the batch's changed test files. The diff answers yes and places the check on the `card` key. The stated reason holds in the code: `runLints` passes an empty base, which `tierlint.Lint` reads as HEAD (`internal/gatecli/failurereport.go:112-139`), and the cards are committed before the batch gate runs, so on the `batch` key the step would see no change. The card placement runs earlier and covers each card's edits.
- Card paths: the post-tier lint loop (`internal/gatecli/run.go:231-240`) runs whenever `request.gate` is set and the call was not cancelled. That covers `--card` calls, a reused tier pass and an empty plan alike, and the no-tier branch at `run.go:80-92` runs the lints too. A `tierlint.Lint` error becomes a "could not run" failed run through `lintFailedRun`.
- Listed on a post-commit key, the step finds nothing against HEAD. The same is true today of `comments` and `pattern`, and the template comment says every lint runs "against HEAD", so this is no new inconsistency.
- Guard parity: apart from F3, Lint and `TestTierTags_OneTierPerTestFile` select the same files. Both use the same `testdata` substring rule. The guard walks nested modules from the root, and Lint reads root-relative git paths. `WorktreePath` is the git top-level, so `git diff` and `ls-files` paths agree. The old side of a rename is skipped as not-exist and the new side is checked. Ignored untracked files are not linted, but the guard still covers them at landing.
- The fixture table moved to `TestFileFailure_FixtureSources` unchanged, so no row or expected outcome was lost or loosened.
- Merge danger `two-way` / `gate`: the diff adds an accepted config value and a verb. It changes no record format and no existing setting's meaning, deletes no data and pushes nothing, so the call holds.
- The change description's claims match the diff. It accurately says the test suites run after it was written.

## Rejected

- None of the lens findings was rejected. The code-tests lens raised the `FileFailure` parse-failure branch and the verb's parent-tree registration only as notes, not findings, and they stay that way: the branch moved without a row at the base either, and the registration is a one-line wiring change.
