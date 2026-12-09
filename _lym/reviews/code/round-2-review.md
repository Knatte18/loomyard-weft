---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "The arbiter ruling arbiter-r1-cade22 accepts the post-landing deferral of the heddle store writes and files the follow-up note, but asks the fixer to rewrite the opening line of _lym/landing/summary.md. Line 3 still reads \"Every rule now stands once, in the place `internal/heddleengine/placement-rules.md` gives it.\", so the ruled fix is not done."
  - id: F2
    status: resolved
    answer: "_lym/landing/summary.md:46 now reads `**Blast radius:** agents`."
  - id: F3
    status: resolved
    answer: The Long text now says a new entry takes render order %d, or the order of the entry it takes over.
  - id: F4
    status: resolved
    answer: applyOrchRules copies legacy.When.Tracks into patch.Tracks for a new entry, its doc comment names the condition, and the LegacyEntryTakenOverWithItsCondition row pins it.
  - id: F5
    status: resolved
    answer: "role-findings.md:34 now opens \"Besides such a workaround, they hold only what holds for this repository alone:\"."
findings:
  - id: F6
    carries: F1
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:3
    summary: The change description's opening line still claims every rule now stands once in its placement-rules place, although the repository and operator heddle entries are only applied after landing, which the ruling on F1 asked this line to say
    fix: "In _lym/landing/summary.md, replace line 3, \"Every rule now stands once, in the place `internal/heddleengine/placement-rules.md` gives it.\", with \"Every rule the shipped text holds now stands once, in the place `internal/heddleengine/placement-rules.md` gives it; the repository and operator heddle entries are applied after landing, as Design decisions lists.\" Change nothing else in the file."
---

### [MEDIUM] The summary's opening claim was not rewritten as ruled

**Location:** `_lym/landing/summary.md:3`
**Issue:** Ruling `arbiter-r1-cade22` accepted that the heddle store writes wait until after landing, on the condition that the opening line of the change description says so.
The round-1 fixer left the line as it was.
Until the follow-up note's writes land, the hub's `orch-rules`, `orch-operator-rules` and `motif-threshold` entries still repeat rules this diff now ships, so the claim that every rule stands once is false.
The ruling makes this fixer work, so it carries as `consistency`, not `decision`.

## Rejected

The incremental round's rules let a new finding be raised only at BLOCKING, and only on a hunk in a file `round-2-changes.md` lists
(`contracts/orchrole/role-findings.md`, `internal/orchcli/rules.go`, `internal/orchcli/rules_test.go`).
The items below are real but fall outside that rule, so they are recorded here for the parent and not raised:

- `internal/heddleengine/board-policy.md`, Profiles section: the shipped policy names `lean` as a profile.
  `lean` exists only in this hub's `_bolt/_lym/config/profiles.yaml`.
  The shipped template `internal/runprofile/template.yaml` has no `lean`, and no reinterpretation adds it.
  On any other hub, an agent that follows this line sets a profile that `runprofile.Profiles.Lookup` refuses.
  By `PATTERN-heddle-instructions` and section 1 of `placement-rules.md`, a rule that holds for this repository alone belongs in the repository layer:
  this hub's `board-policy-skill` entry, applied alongside the other post-landing heddle writes.
  The decision record asks the policy to name `lean`. In this hub, the rendered policy (shipped text plus repository entries) would still meet that.
- `internal/heddleengine/board-policy.md`, Notes and Tasks: the diff drops "A note that waits on something outside lym, such as another machine, a credential or the operator's own trial, stays a note."
  The record drops the full-autonomy exceptions on the grounds that the autonomy stencils give them, but they do not give this one.
  `autonomy-kind-triage.md` keeps only a note that needs a project or profile `wide` as a note.
  `autonomy-kind-draft-offer.md` catches a farm or machine wait later, at release, and has no hold for a credential.
  The sentence belongs in `contracts/stencils/autonomy/autonomy-kind-triage.md`.
- `internal/orchcli/rules_test.go`: the row `LegacyEntryTakenOverWithItsOrder` is redundant.
  `LegacyEntryTakenOverWithItsCondition` sets up and asserts the same order 7 and also checks the condition.
  This is a LOW test-economy point.

Merge danger: `two-way` holds.
Heddle's entry schema does not change, so an older binary reads `repo-orch-rules` as a plain entry.
`agents` covers the shipped instruction text, the board policy, the darn stencils and the orch role that the diff changes.
