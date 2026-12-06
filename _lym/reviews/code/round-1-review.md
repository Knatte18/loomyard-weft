---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/shuttleparity/seats.go#measureCallStandIn
    summary: The stand-in's doc comment says it is the call a hub with no tier gives its darn-write key, but MeasureCall now returns an empty call on such a hub.
    fix: "In internal/shuttleparity/seats.go, replace the second doc line of measureCallStandIn, \"It is the call a hub with no tier gives its darn-write key.\", with \"It is the call a hub gives its darn-write key when that key's tiers take no targets.\" Leave the constant's value unchanged."
    origin: lens:code-affected-set
  - id: F2
    severity: LOW
    class: design
    location: internal/darnengine/spec_test.go#noTierDescription
    summary: The new no-tier row also asserts noTierDescription, static stencil prose in the same else branch noTierStep already proves rendered, so it pins wording and adds no branch coverage.
    fix: "In internal/darnengine/spec_test.go, delete the noTierDescription constant from the const block that holds noTierStep, and drop noTierDescription from the wantInPrompt list of the TestDarnSpec row \"a hub with no test tier tells the gated writer no test run exists, and names no measuring call\", keeping gatedNoGateStep, noTierStep and measureNoSubagent. Update the const block's comment to name one line. Unverified: that the row still fails once the else branch stops rendering; noTierStep sits in that branch, so it should."
    origin: lens:code-tests
---

### [LOW] Stand-in comment names the old no-tier call

**Location:** `internal/shuttleparity/seats.go:221-223`
**Issue:** The doc comment on `measureCallStandIn` says it is "the call a hub with no tier gives its darn-write key".
After this change `gateslot.Config.MeasureCall` returns `""` on a hub that declares no tier (`internal/gateslot/tiers.go:543-545`, pinned by the updated row at `internal/gateslot/config_test.go:1055`), so the comment is false.
The value `lym gate test --gate darn-write -- <args>` is still what a tiered hub whose darn-write tiers take no targets gives.

### [LOW] New row asserts stencil prose beyond branch selection

**Location:** `internal/darnengine/spec_test.go:86-90`, `spec_test.go:168`
**Issue:** `noTierStep` already proves the `{{- else}}` branch of item 3 rendered.
`noTierDescription` sits in that same branch (`contracts/stencils/darn/darn-fragment-make-change-gated.md:58`) and only pins its wording, which the rubric's test-economy rule counts as a new assertion on a stencil's static prose.

## Rejected

- `Loosened-Check:` trailer gives no measured cause (handler): the dropped `TestDarnSpec_Refusals` row pinned a refusal the goal asks to remove, not a tolerance or limit; its input is now valid and the new `TestDarnSpec` row asserts what it renders, so the trailer's stated cause is the behaviour change itself and no measurement applies.
- Change description says item 3 "reads as before" with a call (handler): the next bullet of the same section discloses that the two every-hub lines moved before the branch, and no rule of the tiered wording was dropped or weakened; the `tier3` leave, `{args}` re-run and `IsTestProject` rules are intact.
- `contracts/stencils/stencils.go` embed doc does not mention the no-tier case (lens:code-affected-set, not raised by it): it stays true for every hub that has a call, and is not wrong.
- Optional `lym gate test --gate darn-write` refusal left out (handler): the goal marks it optional, and the change description's reason matches the code, since the same key's lint-only run is the verify gate's path on a hub with no tier.
- Item 1's reported-failure run on a hub with no tier (handler): item 1 already sends the writer to diagnose as usual when the report shows the named test did not run, and the goal's subject is the measuring-run allowance.
