---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/darnengine/passages.go:22
    summary: "mayAskForMeasurements drops the measurement rule for an entry labelled only bug, enhancement or feature with no gate label, although its body or a later Added after Discussion entry may ask for gate measurements, which the Goal says must still get the rule."
    fix: "Render darn-fragment-measurements for every writer, since labels and config cannot rule its case out. In internal/darnengine/passages.go delete mayAskForMeasurements, gateLabel and changeTypes; keep onlyWritesReport and typeLabels, and keep the file's leading comment true. In internal/darnengine/spec.go drop makeChangeList's measurements parameter and its sentence in the doc comment, always put measurementsStencil between the head and docsAndCommitsStencil, remove the measurements value from the stencil.Fill map, remove measurementsStencil from ConditionalPassageStencils (every table build then reads it), restore 'Both are followed by the two fragments every writer reads: measurementsStencil, then docsAndCommitsStencil.' in the comment on the Step 4 constants, and cut 'the prompt leaves that rule out when the entry's labels and cfg rule such an entry out' from DarnTable's doc. In contracts/stencils/darn/darn-fragment-make-change.md remove the {{- if .measurements}} and its {{- end}} around the 'Keep here too the measurement calls' line, which stays, and the 'sets measurements' line of the leading comment. Take 'where it applies' about this fragment out of the leading comments of darn-fragment-make-change.md and darn-fragment-make-change-gated.md, the 'It leaves it out when' line out of darn-fragment-measurements.md, 'for an entry that may ask for gate measurements' out of darn-template-write.md, and 'It is rendered only for a run whose entry may be one.' out of the DarnFragmentMeasurements doc in contracts/stencils/stencils.go. Remove the gate-measurement bullet from internal/darnengine/doc.go. In TestDarnSpec delete the rows 'a change that touches the gate keeps the measurement rule', 'a type the hub added keeps the measurement rule' and 'a board with no research type keeps the measurement rule', and turn the row 'an entry whose types all name a change ...' into one that wants measureSubagentLine, measureNoSubagent and both test-rule headings. In the outcome of docs/research/cherny-workflow-study.md and its entry in docs/research/README.md, name only the .NET and test rules as left out, and say the measurement rule stays because labels cannot rule it out."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/langtable/doc.go:14
    summary: "The new Counter.NamesEmptyInvocation fact is missing from the two texts that list what a counter kind's declaration states, the langtable package doc and pattern/PATTERN-language-table.md."
    fix: "In internal/langtable/doc.go extend the sentence at line 14 so it also names whether a passing run names a project that ran no test. In pattern/PATTERN-language-table.md, under 'Kinds and registries', add the same fact to the sentence that opens 'Its declaration states the results format its tier sets', and leave the rest of the entry as it is."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/stencils.go#LoomFragmentLoosenedCheck
    summary: "The doc of LoomFragmentLoosenedCheck still says the rule is for every brief of a session that commits code, which the diff made false for a study run of the darn writer, and the test-economy fragment's comment names inclusion by name as its only way into a brief."
    fix: "In contracts/stencils/stencils.go give the LoomFragmentLoosenedCheck doc the exception its fragment's own comment already states: bar the darn writer's, which carries it only for a run that may change more than its report. In the leading comment of contracts/stencils/loom/loom-fragment-test-economy.md add that Go gives the darn writer's prompt the fragment for such a run. Change no rule text in either fragment."
---

The .NET and test-rule parts of the change do what the Goal asks.
The measurement part breaks one of its explicit sentences, so the verdict is BLOCKING.

`lym gate test` over the eight packages nearest the change reported tier0 only: 4,255 passed, 0 failed, 88 skipped.
I read no tier1 result.

### [BLOCKING] The measurement rule is dropped for entries that may ask for gate measurements

**Location:** `internal/darnengine/passages.go:22`

**Issue:** The Goal says: "When it cannot be known at render time that a passage is irrelevant, it stays. An entry that asks for gate measurements still gets the measurement rules, whatever its profile."
`mayAskForMeasurements` returns false when the run writes no report, every type label is `bug`, `enhancement` or `feature`, and the `gate` label is absent.

- **Labels do not say what the body asks for.**
  An entry labelled `enhancement,testkit` that asks for test times per package loses the rule.
  The change description concedes the case: such an entry "gets no measurement rule".
- **The scope can change after the prompt is rendered.**
  The parent can add an `Added after Discussion` entry in mid-session, and the prompt tells the writer to follow it.
- **The `gate` exception holds on few hubs.**
  `gate` is a label this hub's `board.yaml` defines.
  The shipped `internal/boardengine/template.yaml` has `labels: {}`, so elsewhere the exception depends on the hub having chosen the same name.

What the writer loses is the step that asks its parent for the calls and their limits.
A gated writer is then left with "Run no `lym gate test` yourself beyond the run item 1 names", and an ungated one with a ban on module-wide runs.

Neither the labels nor the config can rule the case out, so the rule has to stay.
The Goal lists the measurement rules as a candidate only, and its third bullet decides the matter.

### [LOW] Two texts on counter declarations miss the new fact

**Location:** `internal/langtable/doc.go:14`

**Issue:** The diff moves `NamesEmptyInvocation` into `langtable.Counter` and updates that type's doc.
The package doc still lists "the results format the kind's tier sets and the facts for tier validation and farm placement".
`pattern/PATTERN-language-table.md` lists the results format, the test cache and the facts farm placement reads.
The new fact is none of these.

### [LOW] Two texts on the test-rule fragments are out of date

**Location:** `contracts/stencils/stencils.go#LoomFragmentLoosenedCheck`

**Issue:** The Go doc says the fragment is "for every brief of a session that commits code".
A study run of the darn writer commits a report and no longer carries it.
The diff corrected this claim in the fragment's own comment but not here.
The comment of `loom-fragment-test-economy.md` likewise says the fragment ships "for a brief to include by name", while `DarnTable` now reads it from Go.

## Focus points settled

- **Labels and measurements:** a defect, F1.
  Empty labels, an unknown type and a board with no `research` type all keep the rule.
- **Runs that only write a report:** no defect.
  A dossier run may commit nothing, and the study case is the one the Goal names.
  The bug passage's pointer to `## Test economy` never dangles on the shipped types, since `bug` is a type label and a dossier run renders no bug passage.
- **Both list heads:** each condition reads as a well-formed list on and off, by reading the template text.
  No remaining line refers to a dropped passage, and no other rule is dropped or reworded.
- **The .NET lines:** no defect.
  `noTestNotice` prints the line they explain only for a tier whose counter declares the fact.
  The wiring and the gate's own config load use the same `gateslot.LoadConfig`, and an absent config keeps the lines for an ungated writer.
- **The wiring:** no defect.
  `entryLabels` opens the same board config before the new `HubConfig` read, so a broken one is refused there with a way forward.
  Dossier runs read the real labels, not the stubbed `EntryLabels`.
  `internal/shuttleparity/seats.go` passes no labels, which keeps every passage that labels decide.
  No test covers the labels' way from the board to the prompt.
  A break there that loses the labels keeps passages rather than dropping them, so no test is asked for.
- **Statements of the rule:** F2 and F3; the others match the code.

## Rejected

- A study run whose task also asks for a code change loses the test rules (`lens:code-correctness` and `lens:code-scope`, MEDIUM): the Goal names "the test rules in a run that only writes a report" as a candidate and lets the profile and labels decide. A report directory with `research` as the only type is that case, and any second type label keeps the rules.
- An unloadable `gate.yaml` now fails an ungated writer's table (`lens:code-scope`, LOW): `wire` in `internal/loomcli/wiring.go` already returns every `gateslot.LoadConfig` error but an absent file, so such a run stops before the table is built.
- The comment of `darn-fragment-docs-and-commits.md` lacks "where it applies" (`lens:code-affected-set`, NIT): F1's fix joins the measurement fragment for every writer again, which makes the comment true as it stands.
