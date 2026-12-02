---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: contracts/specs/raddle-proposal-spec.md:60
    summary: the spec still defines a part's cost_line as only what the cost figure rests on, while the stencil and the Raddle-Review rubric now require it to say why the part's split stands
    fix: "In contracts/specs/raddle-proposal-spec.md, change the line \"- `cost_line` — one line saying what the figure rests on.\" to \"- `cost_line` — one line saying what the figure rests on and why the part's split stands.\""
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: internal/raddleparser/check_test.go#TestCheck
    summary: risk-settled-invalid gets one TestCheck row per refusal (five rows for one check), against PATTERN-test-speed's rule that a case gets a row of its own only when it broke before or guards something critical
    fix: "In TestCheck, keep SettledRiskPasses, SettledRiskOfATaskGoneFromTheBoardPasses and SettledRiskWhoseTaskIsOpen (the open-task refusal guards a missing dependency, which lands wrong code). Fold SettledRiskCarriedByAPartToo and SettledRiskListingATaskItDoesNotName into one row that does both mutations (settleRiskOnDoneTask, then p.Parts[1].OpenRisks = []string{riskOnDoneTask} and append \"other-open\" to p.SettledRisks[0].Landed) and wants []string{CheckRiskSettledInvalid, CheckRiskSettledInvalid}. Drop SettledRiskWithNoLandedTask and SettledRiskThatIsNoRecordBullet. Unverified: that the merged row still fails when either of its two branches in settledRisks is broken; the exact slices.Equal compare of finding names should make it so."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/lenses/config_test.go#TestConfigTemplate_DecodesAndIsSelfConsistent
    summary: the code-tests entry adds a second pinned sentence on the lens's static prose where the board entry asks only to update the pinned sentences, a new assertion on static prose under the rubric's test economy
    fix: "In the code-tests entry of the wantSentences map, drop \"A missing test for any other single case, branch, refusal or key is no finding.\" and keep only \"Your list: per critical behaviour, the test that pins it, or none.\", so the entry stays one updated pin as before."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:52
    summary: "the Merge danger blast radius names raddle, but the diff also rewrites the shared review lens library (internal/lenses/template.yaml and sets/*.yaml) that every Plan-Review and Code-Review cluster round reads"
    fix: "In _lym/landing/summary.md, change the line \"**Blast radius:** raddle\" to \"**Blast radius:** loom\"."
---

### [LOW] The spec's `cost_line` definition lags the new split rule

**Location:** `contracts/specs/raddle-proposal-spec.md:60`
**Issue:** The stencil (`raddle-template-agent.md`, "say in each part's `cost_line` why its split stands") and the Raddle-Review rubric ("each part's `cost_line` says why its split stands") now put the split's reason in `cost_line`. The spec, which pins the proposal format, still says `cost_line` is "one line saying what the figure rests on". The three texts disagree on what the field holds.

### [LOW] One `TestCheck` row per `risk-settled-invalid` refusal

**Location:** `internal/raddleparser/check_test.go#TestCheck`
**Issue:** The diff adds seven rows for the settled-risk feature, five of them one per refusal of the one new check. `PATTERN-test-speed` and `PATTERN-refusal-way-forward` say refusals are tested broadly and a case gets a row of its own only when it broke before or guards something critical. The open-task refusal guards against a missing dependency, so it is critical. The record-bullet, empty-landed, unnamed-slug and carried-too refusals are none of these.

### [LOW] A new pinned sentence on the `code-tests` lens prose

**Location:** `internal/lenses/config_test.go#TestConfigTemplate_DecodesAndIsSelfConsistent`
**Issue:** The board entry asks to update the pinned `coverage` and `code-tests` sentences. `coverage` keeps one pin. `code-tests` goes from one pin to two, and the added one asserts static lens prose that nothing reads. The rubric's test economy lists a new assertion on static prose as a finding.

### [LOW] The blast radius leaves out the review lenses

**Location:** `_lym/landing/summary.md:52`
**Issue:** The change description's `## Merge danger` names `raddle` as the blast radius. The diff also rewrites the `coverage`, `code-tests`, `test-gaps` and `guard-reach` lenses and the language layers' `test-gaps`. Every Plan-Review and Code-Review cluster round reads those lenses, so a bad lens text reaches review across loom, not only raddle. The `two-way` door holds: the new `settled_risks` key is optional and additive, no config meaning changes, and nothing is deleted or pushed.

## Rejected

- code-correctness F1 (a `landed` span that is no board slug, such as a path, passes as a task gone from the board): this is the documented design. The spec says "A task gone from the board passes as landed", the parser runs no git, and the Raddle-Review rubric line "a `settled_risks` entry naming a task gone from the board that the main branch's history does not show landed" has the reviewer catch it. `ValidateSlug` checks a slug for filing, and nothing shows it would refuse a stale or invented slug.
- code-affected-set F1 (`RecheckBoard` does not re-judge `settled_risks` at filing): it rests on a done task reopening between approval and filing, which no normal run transition produces. A missing re-check there is no case that broke before or that the board entry asks for.
