---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-tests
    location: internal/darnengine/spec_test.go:140
    summary: "TestDarnSpec's report row asserts the stencil's static prose `status: open`, which PATTERN-test-speed forbids: a stencil test may pin only a value Go fills, reads or names."
    fix: "In internal/darnengine/spec_test.go:140, change `wantAfterStep4: []string{reportPath, reportIndex, \"`status: open`\"},` to `wantAfterStep4: []string{reportPath, reportIndex},`. reportPath and reportIndex are both values reportPassage fills, so they stay. Unverified: that the row still fails when reportPassage stops filling report_index; the row keeps reportIndex, which only the Go fill produces."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: contracts/stencils/darn/darn-fragment-report.md:9
    summary: "The report passage now tells every darn writer with any darn.report_dir to open its report with the preamble `<report_dir>/README.md` defines and to list it in that index. darn.report_dir is a general hub setting, so a repository whose report directory has no such index gets an instruction it cannot follow."
    fix: "In contracts/stencils/darn/darn-fragment-report.md, replace the two added lines (9 and 10) with wording that applies only when the index exists and defines a preamble. For example: \"When `{{.report_index}}` defines a report preamble, open the report with it: right under the title, a fenced `yaml` block of the study's `date`, `commit`, `by`, `status` and `outcome`, with `status: open`, since nothing has acted on the study yet; and list the report in that index with an outcome that opens `open`.\" Leave spec.go's report_index fill and the header comment as they are. Update the sentence in internal/darnengine/doc.go (\"The report opens with the preamble that directory's `README.md` defines.\") and the reportPassage and DarnTable doc comments in internal/darnengine/spec.go to say the preamble applies when that index defines one."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:57
    summary: "Work item 3 asks that the hub rules which send an exploration to darn `docs` name `research` instead. The hub's `research` type label in board.yaml still reads 'runs as darn with profile docs', and the summary says the orch-rules line is unchanged too. Both live in hub-wide config modules, board and heddle, which a task session may not write."
    fix: "For the hub orch or the operator to apply from the prime worktree: in the hub-wide `board` module, set types.research to \"a measurement, bench or study; runs as darn with profile research, never as loom\" through lym config board. In the hub's heddle orch rules, change the line that sends an exploration to profile `docs` so that it names `research`, through lym heddle set. Alternatively, accept the gap and keep the summary's note that these need a hand edit. The code in the diff stays as it is either way."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:62
    summary: "The Merge danger door is called two-way, but the diff changes what a config setting means. The shipped `docs` profile in the hub's `profiles` config drops report_dir, and the bench-pair guard no longer admits a run on `docs`. A task already filed or seeded on `docs` for a bench therefore writes no report and is refused its bench pairs once the hub reconciles."
    fix: "In _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`. Leave the `**Blast radius:** darn` line as it is."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/roleguard.go:3
    summary: "Three comments still say a docs run or bench makes bench pairs, but the guard now admits only the research profile: the roleguard.go file header (line 3), roleguard.go:338-339 and internal/battenshed/doc.go:110."
    fix: "In internal/fabriccli/roleguard.go:3, change \"a docs run's darn writer\" to \"a research run's darn writer\". At roleguard.go:338, change \"A darn writer on a docs run\" to \"A darn writer on a research run\". At roleguard.go:339, change \"a docs bench\" to \"a research bench\". In internal/battenshed/doc.go:110, change \"a docs bench's darn writer\" to \"a research bench's darn writer\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/README.md:35
    summary: "The README says each index entry ends with the same outcome as its report, but seven entries differ. Six superseded preambles open 'superseded by [link]' while their index lines open 'superseded;', and outside-review-2026-12-03 has a different wording in each place."
    fix: "In docs/research/README.md:35, replace \"Each study's entry in this index ends with the same outcome.\" with \"Each study's entry in this index ends with the study's outcome, which may be shorter than the preamble's.\" Leave the check and the index lines as they are."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/researchpreamble_test.go:132
    summary: "The README says `status` and `outcome` always have a value, but researchPreambleProblems accepts `outcome: unknown`. The rule the index states is therefore not enforced."
    fix: "In researchPreambleProblems (cmd/lym/researchpreamble_test.go:132), after the per-field missing loop, add a check that appends \"preamble outcome is unknown; an outcome always has a value\" when strings.TrimSpace(preamble.Outcome) == researchUnknown. Add the same refusal to the Enforcement paragraph of pattern/PATTERN-research-preamble.md. No listed report holds `outcome: unknown` today; this is unverified beyond the 194 preambles' status tally."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: cmd/lym/researchpreamble_test.go:166
    summary: "linksExistingFile accepts a link to any existing path, a directory or the superseded report itself included. A superseded outcome then passes without linking the report that replaced it."
    fix: "In linksExistingFile (cmd/lym/researchpreamble_test.go:166), take the report's own path as a parameter. Count a link only when fs.Stat returns no error, the info is not a directory (!info.IsDir()), and the cleaned target differs from that path. Pass reportPath from the call in researchPreambleProblems."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: cmd/lym/researchpreamble_test.go:55
    summary: "parseResearchIndex silently skips an index entry whose shape researchEntryPattern does not match, such as a `*` bullet or a link with a title, so that report goes unchecked. Only the floor of 100 guards against a miss, and it catches only a wholesale one."
    fix: "In parseResearchIndex (cmd/lym/researchpreamble_test.go:81), also match lines of the form `^\\s*[-*] \\[[^\\]]*\\]\\(` with a second pattern. Report a line that matches it but not researchEntryPattern as an entry whose report field holds the raw line, so that researchPreambleFailures fails it as unreadable. Alternatively, return such lines separately and fail each one with \"index entry on line N is not in the `- [name](path)` shape\"."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/speed/fabric-core-remeasure-2026-12-01.md:6
    summary: "Fifteen `by` fields name an agent with no model, although the README asks for the model where an agent wrote it: fourteen read `by: Claude`, and one reads only the slug `fabric-core-records-guards`."
    fix: "In each listed report whose preamble line is exactly `by: Claude`, change it to `by: Claude, model unknown`, unless the report, its adding commit or its run record names the model, in which case write that model. In docs/research/speed/fabric-core-remeasure-2026-12-01.md:6, change `by: fabric-core-records-guards` to `by: fabric-core-records-guards, darn writer, model unknown`, or to the model the run's archived writer session names. Find the fourteen with grep -rlx 'by: Claude' docs/research."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: cmd/lym/researchpreamble_test.go:282
    summary: "The ExtraField row of TestResearchPreamble_FailuresNameTheBreak pins yaml.v3's own error text, including the Go type name main.researchPreamble. A library upgrade or a type rename breaks the row with no change in behaviour."
    fix: "In TestResearchPreamble_FailuresNameTheBreak, change the ExtraField row's want to []string{\"docs/study.md: has a preamble that is not the five fields\"}. Change the comparison to require len(got) == len(tt.want) and strings.HasPrefix(got[i], tt.want[i]) for each i, in place of the joined-string equality. Unverified: that every other row still fails as before under the prefix comparison; each of their wants is a whole failure line, so a prefix match on it is exact."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-research-preamble.md:23
    summary: "The Enforcement paragraph says the check fails 'a missing, unknown or malformed field', which reads as if a field holding `unknown` fails. The check refuses an extra key, and it allows `unknown`."
    fix: "In pattern/PATTERN-research-preamble.md:23, change \"a missing, unknown or malformed field\" to \"a missing, extra or malformed field\"."
---

### [BLOCKING] The darn spec test pins the stencil's static `status: open` prose

**Location:** `internal/darnengine/spec_test.go:140`
**Issue:** The report row's `wantAfterStep4` holds `` "`status: open`" ``, which is literal wording in `contracts/stencils/darn/darn-fragment-report.md` and no value Go fills. `PATTERN-test-speed` says no test pins a stencil's static prose, and review guards the wording. The rubric lists a new assertion on a stencil's static prose as a test-economy finding. A listed constraint's violation is blocking.

### [MEDIUM] The report passage orders a preamble from an index that may not exist

**Location:** `contracts/stencils/darn/darn-fragment-report.md:9`
**Issue:** `reportPassage` fills `report_index` for every non-empty `darn.report_dir`. The passage then tells the writer, unconditionally, to open the report with the preamble that `<report_dir>/README.md` defines and to list the report in that index. lym runs on any repository, and `darn.report_dir` is a general setting (`internal/darnengine/template.yaml:7`), so a hub whose report directory has no such index gets an instruction it cannot follow.

### [MEDIUM] The hub rules that still send explorations to `docs` are not changed

**Location:** `_lym/landing/summary.md:57`
**Issue:** Work item 3 ends with "The board policy and the hub rules that send an exploration to darn `docs` name `research` instead." The shipped board policy is changed. The hub's `board.yaml` `research` type still says "runs as darn with profile docs", and the summary says the orch-rules line is unchanged too. Both are hub-wide modules, which a task session cannot write, so the parent or operator must apply the change or accept the gap.

### [MEDIUM] The door is called two-way for a change of a config setting's meaning

**Location:** `_lym/landing/summary.md:62`
**Issue:** The rubric makes a `two-way` call a finding when the diff changes what a config setting means. The `docs` starting profile in the hub-wide `profiles` module loses `report_dir`; the hub's reconcile follows the template and drops it from the hub's file (`internal/runprofile/doc.go:55`). The bench-pair guard admits only `research`. A bench filed or seeded on `docs` therefore changes behaviour, so the door is one-way. `darn` covers the blast radius: the writer prompt, the darn writer's bench pairs and the retro darn task.

### [LOW] Comments outside the hunks still say a docs run makes bench pairs

**Location:** `internal/fabriccli/roleguard.go:3`
**Issue:** The diff updated the comments at `benchPairAdmitted` and `injectedPathsAreOwn` but left these unchanged: the file header, the comment at lines 338-339, and `internal/battenshed/doc.go:110`. All three now contradict `roleguard.go:173`.

### [LOW] The README's "same outcome" rule is broken by seven entries

**Location:** `docs/research/README.md:35`
**Issue:** Six superseded preambles open "superseded by [link]" while their index lines open "superseded;". `outside-review-2026-12-03` keeps the different wording it had in each place. The PATTERN entry and the check require only that the index outcome opens with the status word, so the README states a stricter rule than either.

### [LOW] `outcome: unknown` passes, though the README says an outcome always has a value

**Location:** `cmd/lym/researchpreamble_test.go:132`
**Issue:** The missing-field loop rejects only empty values, and `unknown` is not in the status-word list, so an acted-on study with `outcome: unknown` and an index outcome of `unknown` passes every check.

### [LOW] A superseded outcome may link a directory or the report itself

**Location:** `cmd/lym/researchpreamble_test.go:166`
**Issue:** `fs.Stat` succeeds on directories and on the report's own path, so the successor check passes for a link that names no replacing report.

### [LOW] Index entries in another shape are skipped silently

**Location:** `cmd/lym/researchpreamble_test.go:55`
**Issue:** `researchEntryPattern` matches only `- [name](path)` with no title and no space. An entry written as `* [x](a.md)` or `- [x](a.md "t")` is not counted and its report is not checked. Only the floor of 100 guards against this.

### [LOW] Fifteen `by` fields name an agent but no model

**Location:** `docs/research/speed/fabric-core-remeasure-2026-12-01.md:6`
**Issue:** Work item 1 defines `by` as the run slug or writer "and the model where an agent wrote it", with `unknown` for a field the sources do not give. Fourteen preambles read `by: Claude` and one reads only a run slug. Each leaves the model out instead of stating it or writing it as unknown.

### [LOW] The extra-field row pins yaml.v3's error message

**Location:** `cmd/lym/researchpreamble_test.go:282`
**Issue:** The row's expected line includes `yaml: unmarshal errors:` and `field model not found in type main.researchPreamble`. Both are library text and a Go type name, not the check's own behaviour.

### [NIT] The PATTERN background says "unknown" where it means an extra key

**Location:** `pattern/PATTERN-research-preamble.md:23`
**Issue:** The check allows the value `unknown`, so "a missing, unknown or malformed field" misstates what fails.

## Rejected

- Part of the code-tests lens's LOW finding is rejected: that each refusal in `TestResearchPreamble_FailuresNameTheBreak` must fold into fewer rows. `PATTERN-test-speed` covers many refusals of one kind with one table-driven test, which this is. Only the yaml-text brittleness is kept, as F11.

## Focus departures

- "Preamble fields under docs/research/: sample reports across folders and statuses and check date, commit and by against the report text, git history and any run records."
  I checked every listed report's commit for whether it resolves and lies on `main`. Four resolve to nothing; the summary declares them and they keep the report's stated value. I also tallied every `by` value's shape, and sampled the `by: Claude` reports' text and adding commits. I did not open the archived run records behind any `by` or `unknown` value, so this review does not judge whether the 111 `unknown` writers could have been read from them.
- "Preamble status and outcome under docs/research/: sample against the removed outcome line, the git log and the index entry."
  I checked every superseded preamble's link target and successor, and every index outcome against its preamble. I did not check each acted-on item's landing commit against the git log.
