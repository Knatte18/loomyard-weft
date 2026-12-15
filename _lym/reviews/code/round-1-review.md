---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomrecipe/recipekeys.go#CodePerchGate
    summary: CodePerchGate lost its only production caller (the deleted loomcli codeBudgetZero) and is now reachable from tests alone, against PATTERN-test-only-code
    fix: "Delete func CodePerchGate and its doc comment from internal/loomrecipe/recipekeys.go (lines 100-117). Delete the CodePerchGate paragraph from internal/loomrecipe/doc.go (line 38 and the line after it). In internal/loomrecipe/samplerrecipe_test.go, delete the t.Run(\"code perch gate accessor\", ...) subtest (lines 87-110) and drop the clause \"that CodePerchGate answers that gate;\" from TestSamplerRecipe's doc comment (line 18). shedbuild.RowEntryGate keeps its production caller in internal/loomrecipe/firstsession.go:100. Unverified: that another test still pins the sampler.code_review entry gate on the Code-Review rows; TestSamplerRecipe's doc says it asserts the rows are left out unless the key holds, which I did not read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/landingshed/finalize_verify_test.go
    summary: "The deleted TestMergeIn_PlanVerifyFailureRecord held the only assertions on the shared landing failure recorder that Finalize still runs (verifygate.go:125, :166): a told trace copied onto the record, a trace error, an empty HEAD skipping the trace, and a build-failure line writing build: true with the blocked tier. No test now asserts them, and no commit carries a Loosened-Check: trailer."
    fix: "Add a table test to internal/landingshed/finalize_verify_test.go over newFinalizeGateFixture, with the deleted rows from parentalign_test.go as its model (the \"a build failure line writes a build record\" and \"a told trace lands in the record\" subtests). Set fx.gate.gate.recorder.traceFailure and failingTests as finalize_gate_test.go:83 builds the recorder. Write a verify log with writeVerifyLog, including gateslot.BuildSummaryLine for the build row. Script a failing gate. Then assert ReadLandingFailure's Cards, LaterRange and Untraced against a fixed FailureTrace literal, and Build true, Tier 1 and no Tests for the build row. Unverified: that the Finalize call reaches the recorder with a non-empty HEAD in that fixture, and that the new test fails once the recorder's trace copy or build branch is broken."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/shed-recipe-spec.md:166
    summary: The spec still says only the DarnWrite, PlanWrite and DiscussionWrite rows take a gate element's fixer key and that every other row refuses it, but the Implementer row now takes fixer and guards on its guards element
    fix: "In contracts/specs/shed-recipe-spec.md:166-168, name the Implementer row beside DarnWrite, PlanWrite and DiscussionWrite. State that its fixer key sits only on the element named guards, which also carries guards (the gate key of the row's guard pass) and attempts. State that the row takes the element out before it builds the implementer and runs the pass once the implementer reports Done. This matches internal/shedrecipe/doc.go and entries_implementer.go."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedrecipe/entries_implementer.go#guardPassWhenDone
    summary: The recorded closure marks the guard tests failed on any error or non-pass, so the parent's notice says they still fail after the cold fixer even when no fixer ran, such as a guards call error, a pending or terminal result, or a fixer that could not start
    fix: "In guardPassWhenDone's recorded closure, store failed as true only for a result the guard pass's fixer could act on: err == nil && !result.Passed && !result.Pending && !result.Terminal. In internal/loomshed/guardpass.go, leave WithGuardPassOnDone's notice text as it is for that case. If notices are wanted for the other outcomes too, give them their own wording that names that no fixer ran. Add one row to TestImplementerEntry_GuardsElement, or one in guardpass_test.go through a recorded closure, where a terminal guards result posts no 'still fail after the cold fixer' line."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: internal/landingshed/handback.go:46
    summary: "HaltFixerOverCaps (\"fixer-over-caps\") has no writer left, since only the deleted ParentAlign.judgeFixerChange raised it. docs/overview.md:1838 still names an over-cap fixer as a landing halt cause."
    fix: "Delete the HaltFixerOverCaps constant and its comment from internal/landingshed/handback.go:46-47. In docs/overview.md:1838, change \"Its causes are a spent or over-cap fixer and fix reviews out of rounds.\" to \"Its causes are a spent or failed fixer and fix reviews out of rounds.\", matching role-landing-halts.md."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: internal/landingshed/fixer.go:55
    summary: "FixerInputs.AlignedTip and the aligned_tip value are Parent-Align leftovers: Finalize passes \"\" as the aligned tip (finalize.go:1296), the stencil body renders no {{.aligned_tip}}, yet the field's comment, the optional list and the stencil header still carry it"
    fix: "Remove the AlignedTip field and its comment from FixerInputs in internal/landingshed/fixer.go. Remove the \"aligned_tip\" value (line 119) and its entry in the optional list (line 125), and drop AlignedTip from the doc comments at lines 38 and 78. In internal/landingshed/fixerrun.go, stop filling AlignedTip (line 183) and pass only the merged tip to run. Change finalize.go:1296's call to match. Drop aligned_tip from contracts/stencils/landing/landing-template-fixer.md's header comment (line 9). Update the aligned_tip assertions in fixer_test.go (lines 33, 80-81, 97, 106) and fixerrun_test.go:649-650 to the merged tip alone."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/landing-fixer-report-spec.md:16
    summary: The fixer report spec still defines a Parent changes section and an escalate verdict for a parent change that conflicts with the record, both from the removed parent-align mode, while the only mode left judges no parent change
    fix: "In contracts/specs/landing-fixer-report-spec.md, reword the ## Parent changes bullet (lines 16-18) to say the section stays empty, since the finalize-mode fixer judges no parent change. Reword the escalate verdict and the ## Conflict section (lines 20-32) to the case the finalize-mode fixer can still escalate on: a failure whose fix needs a decision the record does not make. Unverified: whether ParseFixerReport refuses a report without the Parent changes heading; keep the heading if it does."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:64
    summary: "The gate-key table row for darn-guards still names Darn-Write's guard pass alone. The diff's line 176 now says the key also runs in Weave's guard pass."
    fix: "In pattern/PATTERN-test-speed.md:64, change the darn-guards row's site cell to \"Darn-Write's guard pass, each time its verify gate passes, and Weave's guard pass once its implementer is done; a failure goes to the row's cold gate fixer, never to the writer\"."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-rubric-code-review.md:194
    summary: "\"A finding about an input file itself is never raised; each finding is about the code.\" was the tail of the removed ## Review input section and now sits orphaned under ## Amendment, where no input file exists"
    fix: "Delete the line \"A finding about an input file itself is never raised; each finding is about the code.\" from contracts/stencils/loom/loom-rubric-code-review.md (line 194) and the blank line before it."
---

### [BLOCKING] CodePerchGate is now test-only code in a production file

**Location:** `internal/loomrecipe/recipekeys.go:104`
**Issue:** `codeBudgetZero` in `internal/loomcli/landingdeps.go` was `CodePerchGate`'s one production caller, and the diff deletes it along with the `CodeReviewOff` seam.
A tree-wide grep finds `CodePerchGate` only in `recipekeys.go`, the package doc at `internal/loomrecipe/doc.go:38` and `internal/loomrecipe/samplerrecipe_test.go:96-108`.
`PATTERN-test-only-code` requires every function outside a `_test.go` file or test-support package to be reachable from a `main` package.
The goal also asks the change to drop code that only Parent-Align used.
The background of `PATTERN-test-speed` says dead code waits for the upkeep run, so no verify gate on this tree catches it.

### [MEDIUM] The shared landing failure recorder lost its only trace and build-record assertions

**Location:** `internal/landingshed/finalize_verify_test.go`
**Issue:** The deleted `internal/landingshed/parentalign_test.go` held `TestMergeIn_PlanVerifyFailureRecord`.
Its subtests asserted four things on `failureRecorder`, which `newLandingGate` builds for Finalize too (`verifygate.go:125`, `:166`):
- a told trace is copied onto the landing failure record;
- a trace error writes the record without the trace;
- an empty HEAD calls no trace;
- a build summary line writes `build: true` with the blocked tier and no tests.

No remaining landingshed test names `traceFailure`, and none asserts `failure.Build`.
`TestFinalizeVerify_Fail` asserts only the record's kind and log.
No commit of the range carries a `Loosened-Check:` trailer, so these are removed checks on behaviour the diff keeps.

### [MEDIUM] shed-recipe-spec still limits the gate fixer key to three rows

**Location:** `contracts/specs/shed-recipe-spec.md:166`
**Issue:** The spec says only the `DarnWrite`, `PlanWrite` and `DiscussionWrite` rows take a gate element's `fixer` key, and that any other row refuses it.
`internal/shedrecipe/doc.go` was updated to add the Implementer row, and `entries_implementer.go` reads `fixer` and `guards` on the `guards` element.
The spec now contradicts the code it pins.

### [LOW] The guard pass notice misreports outcomes where no fixer ran

**Location:** `internal/shedrecipe/entries_implementer.go#guardPassWhenDone`
**Issue:** The recorded closure runs `failed.Store(err != nil || !result.Passed)`.
`gatefixer`'s guarded loop lets the entry's pass stand without spawning a fixer in four cases (`internal/gatefixer/rowgate.go:231-263`):
- the guards call errors;
- it returns a pending or terminal result;
- the fixer cannot start;
- the budget is already spent.

`WithGuardPassOnDone` then posts "the guard tests still fail after the guard pass's cold fixer" (`internal/loomshed/guardpass.go:339`), so a runner crash or a refused gate call reaches the orch as unfixed test failures.

### [LOW] HaltFixerOverCaps and the over-cap halt cause outlive Parent-Align

**Location:** `internal/landingshed/handback.go:46`
**Issue:** The only writer of `HaltFixerOverCaps` was `ParentAlign.judgeFixerChange`, which the diff deletes.
A grep finds no other reference.
`docs/overview.md:1838` still lists "a spent or over-cap fixer" as a landing halt cause, while the diff already corrected the same cause in `contracts/orchrole/role-landing-halts.md`.

### [LOW] The aligned tip is still carried into the fixer table though nothing renders it

**Location:** `internal/landingshed/fixer.go:55`
**Issue:** The fixer stencil's only `{{.aligned_tip}}` was in the removed parent-align paragraph.
Finalize calls the fixer loop with `[2]string{"", mergeRecord.MergedTip}` (`internal/landingshed/finalize.go:1296`), so `AlignedTip` is always empty.
Still, `FixerInputs.AlignedTip`, its comment ("the tip the parent's changes are read from"), the `aligned_tip` value and optional entry, and the stencil header's list of optional values all remain.

### [LOW] The fixer report spec still describes the removed parent-align mode

**Location:** `contracts/specs/landing-fixer-report-spec.md:16`
**Issue:** The spec's `## Parent changes` section is defined as the fixer's judgements of parent changes against the record, "empty in `finalize` mode".
Its `escalate` verdict is defined as a parent change that conflicts with a decision of the record.
Both describe the parent-align mode the diff removes.
The stencil now tells the fixer to "Judge no parent change and align nothing".

### [LOW] PATTERN-test-speed's darn-guards row names one of the key's two sites

**Location:** `pattern/PATTERN-test-speed.md:64`
**Issue:** The table row still reads "Darn-Write's guard pass, each time its verify gate passes".
The diff's edit at line 176 of the same file says the key runs in the guard pass of Darn-Write and of Weave.

### [LOW] An orphaned review-input sentence remains in the Code-Review rubric

**Location:** `contracts/stencils/loom/loom-rubric-code-review.md:194`
**Issue:** The diff removes the `## Review input` section but keeps its last line.
That line now sits under `## Amendment` and speaks of an input file, which no longer exists.

## Rejected

- Lens code-affected-set, NIT on `docs/overview.md:1955-1961` (the arras key list does not name `arras.gate_fixer`): the list is not exhaustive. It already omits `arras.plan.gate_fixer`, `arras.plan.split` and the `parts` keys, and `arras.yaml` documents the new key.
- Lens code-affected-set, NIT on `contracts/specs/implementer-spec.md` (no mention of the guards element): the spec pins the implementer's contract and the row's edges, which the diff updated. The guard pass is the row's own step, which the implementer never sees, and `shedrecipe/doc.go` documents it.
- Handler candidate on the merge-danger call (`two-way`, `loom`): a revert restores the row, the gate template and the landing key. The retired key and the dropped `review_inputs` field decode under the tolerant readers. Runs parked at Parent-Align recover through the goto the shed error names, which the change description states.
- Handler candidate on the gate-quiescence filter matching the guards element by its `fmt.Sprint` text: the test still fails on any other added or changed gate entry, so it still checks what its name says.

## Handler notes

- Every focus entry was driven.
  - The guard pass runs once at Done, after the format step, the same for both implementers.
  - A failure goes through `Env.GateFixer` to at most attempts-plus-one cold fixers, and leftovers go to Finalize with a notice.
  - A missing `darn-guards` key, or an empty `arras.gate_fixer`, runs no pass.
  - Leftover Parent-Align names remain only in measurement reports under `docs/research/` and in `reportengine`'s deliberate legacy constant.
  - The hub `_bolt` `gate.yaml` key is untouched, as the ruling says.
  - The `cmd/lym` marker edits are uniform, one line each, with no tier or guard line lost.
  - No commit departs from the record without saying so.
- The code-scope fork's prompt carried its lens text with the first sentence reworded: "List the decisions: where a plan is…" became "Where a plan is the answer key, list each…". The meaning was unchanged.
