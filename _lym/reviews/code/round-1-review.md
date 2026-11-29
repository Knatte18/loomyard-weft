---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/darn/darn-fragment-make-change-gated.md:10
    summary: Step 1 has the writer run the reported failure's test itself through --tier for every tier, tier3 included, so a reported tier3 failure makes the writer start a billed LLM run that PATTERN-test-speed reserves to the operator and PATTERN-test-stand-ins routes through the parent; nothing in lym gate test refuses it.
    fix: "In step 1 of the gated fragment, keep the self-run for every tier but tier3 and add an exception for a tier3 test, for example: \"When the named test is a `tier3` test, run nothing: running `tier3` is the operator's call, so ask your parent with `lym creel post --parent --expect-reply \"<text>\"`, naming the test exactly and its tier, and end your turn to wait; with no parent, diagnose the failure without the run.\" Then bring the three docs that describe the run into line in the same commit: the fragment's header comment (lines 1-4), the `DarnFragmentMakeChangeGated` doc comment in contracts/stencils/stencils.go, and the `DarnInputs.GateFixed` and `DarnTable` doc comments in internal/darnengine/spec.go. Each should say the writer runs the reported failure's test itself unless it is a tier3 test, which it asks its parent to run. The PATTERN constraint outranks the board entry's \"drop the ask\" for this one tier."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-tests
    location: internal/darnengine/spec_test.go:89
    summary: The new constants gatedReportedFailureRun and gatedReportedFailureAsk, and their uses in TestDarnSpec's gate-fixed row, pin the gated fragment's static prose, which PATTERN-test-speed's test economy forbids; gatedNoGateStep already shows Go chose the gated fragment.
    fix: "In internal/darnengine/spec_test.go, delete the const block holding gatedReportedFailureRun and gatedReportedFailureAsk (lines 86-91, with its comment). Remove gatedReportedFailureRun from the gate-fixed row's wantInPrompt (line 163) and gatedReportedFailureAsk from its wantNotInPrompt (line 165). The entry is labelled bug and no other test can reach a stencil wording change, so ask the parent with `lym creel post --parent --expect-reply` to record a `No test seam` entry with `lym loom decision add`, the one record still taken after Code-Review opens. Name it in the change description, and drop the change description's claim in `## Tests` that the two assertions fail on the previous fragment."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/darnengine/spec_test.go:83
    summary: Lengthening gatedNoGateStep loosened the ungated rows' absence checks in TestDarnSpec (line 137) and TestWire_DarnRecipe (wiring_darn_test.go:343); the one Loosened-Check trailer names only TestWire_DarnRecipe, and its cause is a string mismatch, not a measurement.
    fix: "Set gatedNoGateStep to the stable prefix \"3. Run no `lym gate test` yourself\", with no trailing period and no \"beyond …\" tail, in both internal/darnengine/spec_test.go:83 and internal/loomcli/wiring_darn_test.go:306. The prefix still matches the gated line whatever F4's rewording, and makes each absence check at least as strict as at base, so no Loosened-Check trailer is needed."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/darn/darn-fragment-make-change-gated.md:24
    summary: "\"beyond step 1's run\" means item 1 of Step 4, but the rendered prompt has a `## Step 1 — Read the task` heading with no run, and item 1 itself says \"Step 3 settles it\" for the template's Step 3; a writer can read the lower-case step 1 as the prompt's Step 1."
    fix: "Reword line 24 to name the item without a step number that clashes with the template's headings, for example \"3. Run no `lym gate test` yourself beyond the run item 1 names.\" F3's prefix constant still matches it."
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: internal/darnengine/spec.go:95
    summary: "In DarnTable's doc comment, the sentences the diff inserts make \"They act only on what the verify gate's fixer leaves\" read as the two runs, not the writer and its subagents."
    fix: "Change line 95 to \"The writer and its subagents act only on what the verify gate's fixer leaves.\""
---

### [BLOCKING] The writer's own run of a reported failure's test reaches tier3

**Location:** `contracts/stencils/darn/darn-fragment-make-change-gated.md:10`

**Issue:** Step 1 says to run `lym gate test --tier <its tier> <its package> -- <selector>` for whatever tier the reported failure names.
`pattern/PATTERN-test-speed.md:65-69` says no gate runs `tier3` and that running it is the operator's call, because it is billed and nondeterministic.
`pattern/PATTERN-test-stand-ins.md:75` says a run asks its parent for it.
On this hub `tier3` is not marked `manual` (`_bolt/_lym/config/gate.yaml:34-41`).
gatecli's only run-agent tier refusal is the package-less `tier2` call (`internal/gatecli/run.go:444`), and its only `BilledTier` refusal is for `--copies` (`run.go:478`), so `lym gate test` does not refuse the writer's `tier3` call.
The old route through the parent kept that call with the operator.
The board entry asks to drop the ask outright, but a listed PATTERN constraint wins over it for `tier3` (instruction 1's conflict rule).

### [BLOCKING] TestDarnSpec pins the gated fragment's static prose

**Location:** `internal/darnengine/spec_test.go:89`

**Issue:** `gatedReportedFailureRun` ("run that test once on your base yourself,") and `gatedReportedFailureAsk` ("asks the parent to run that test once on your base") are wording of the fragment.
They are not a marker, a Go-filled value or a fragment choice.
`pattern/PATTERN-test-speed.md:292-296` says "No test pins a stencil's static prose", and the rubric's test economy names a new assertion on a stencil's static prose as a finding.
The gate-fixed row already proves that Go chose the gated fragment through `gatedNoGateStep`.

### [LOW] Absence checks loosened by the longer gatedNoGateStep

**Location:** `internal/darnengine/spec_test.go:83`

**Issue:** The ungated row's `wantNotInPrompt` (`spec_test.go:137`) and the wiring test's `absentStep` (`wiring_darn_test.go:343`) now forbid only the longer string "…yourself beyond step 1's run.".
Forbidding a longer string is a weaker check than forbidding the old one.
Commit 4715a4b5c, which changed `TestDarnSpec`, carries no `Loosened-Check:` trailer.
The trailer on 50af1ab61 explains a string mismatch rather than a measured cause, and a prefix constant avoids the loosening entirely.

### [LOW] "step 1's run" clashes with the prompt's Step 1 heading

**Location:** `contracts/stencils/darn/darn-fragment-make-change-gated.md:24`

**Issue:** `darn-template-write.md:29` renders `## Step 1 — Read the task`, and the fragment fills Step 4.
Item 1 refers to the template's "Step 3" with a capital, while item 3 refers to its own item 1 as "step 1".
A writer cannot tell from the case alone which one is meant.

### [NIT] DarnTable's "They" lost its antecedent

**Location:** `internal/darnengine/spec.go:95`

**Issue:** The sentences before line 95 now describe the two runs, so "They act only on what the verify gate's fixer leaves" reads as being about the runs.

## Rejected

- code-correctness F2, which asked for an explicit "ran and failed" outcome in step 1: a failing run is the task's default path, which the next sentence ("Edit the repository to make the change") covers, and the base wording had the same shape.
- code-scope reported no findings; its trace (each goal point built, every other hunk forced by one) agrees with the handler's reading.

## Notes on the focus

- tier3 against PATTERN-test-speed, PATTERN-test-stand-ins and gatecli: settled as F1.
- Steps 1 to 3 read whole: the single-run exceptions, the subagent rule (item 2 tells subagents to run no gate), the measuring call and the gate-measurement ask agree with each other and with `darn-template-write.md`, apart from F4. The outcomes passed, not run and failed are all covered; see Rejected.
- Doc comments in `stencils.go` and `spec.go` and the fragment header match the new behaviour, apart from the tier3 exception F1 adds and the NIT F5. No other repository doc (`internal/darnengine/doc.go`, `docs/overview.md`, the engine `darn-subagents.md` blocks) described the ask.
- The wiring test line and the spec_test constants: settled as F3 and F2.
- The `Root-Cause:` trailer on 4715a4b5c names the defect, the fragment routing the run to a parent that runs no tests. The `two-way` door and the `darn` blast radius fit a stencil and doc-comment change.
