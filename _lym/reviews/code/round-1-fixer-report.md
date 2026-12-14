---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The held rule is stated for held findings not ruled in scope, as proposed. The narrowing line was not limited to in-scope findings, since an ordinary finding a ruling rejects in part would then be carried whole and built."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The premise check sits in the block's closing lines, so it covers every finding a ruling bears on and not only the in-scope ones narrowedByRulingMark marks. The claim that the fixer then acts under the mistaken-ruling rule was dropped, since that rule covers a message or notice and not text in a fix key."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The mark and the closing line no longer claim the ruling is the later call. The proposed exception for a later in-scope call was not added: the prompt gives the reviewer no time for that call, and the call is a list of finding ids that names no work, so the reviewer cannot apply it. The change description states the gap."
  - id: F6
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1, F2, F3, F5 (`internal/burlerengine/prompt.go`, `doc.go`, `prompt_test.go`, `contracts/stencils/burler/burler-step-review.md`):
  the closing lines narrow a finding a ruling bears on, keep the held rule for held findings not ruled in scope, and have the review check a ruling's premise.
  The in-scope mark and the step's in-scope rule say the same.
- F4 (`internal/loomcli/ruling.go`, `ruling_test.go`, `decision_test.go`, `doc.go`, the parent directive and fix step stencils, `internal/parentdirective/doc.go`, `docs/overview.md`):
  `decision rule` posts a notice quoting the ruling to the run's live agents and refuses a call too long for it.
  The review's unverified point is settled: the verb already reads the run status, so it passes the halted state from it.
  The parent directive admits the new notice, and the fix step's ruling rule covers a ruling that narrows a finding of another class.
- F6 (`internal/discussionparser`, `internal/shedadapters`): `RecordedRulings` returns the block texts, and `RecordedRuling` is gone.
- `_lym/landing/summary.md` describes the above; `lym loom validate-description` passes.

Red-checked:

- `TestComposePrompt_PriorRounds`, row `RulingRecordedSinceNarrowsTheInScopeCall`: with the narrowing mark also written for held findings, the once-only check failed.
  With the held-rule wording and the premise sentence changed, both `want` checks failed.
- `TestDecisionRuleVerb`: with no notice line posted, `ParentRulesOnAClosedScope` failed on the posts.
  With the length guard off, `CallTooLongForTheNoticeIsRefused` failed.
- `TestDecisionNoticeOpening_NamedByParentDirective`: with the stencil's quoted opening shortened, it failed.

## Self-check

- fix-code-correctness, LOW, stencil and block disagree on an uncheckable premise: fixed.
- fix-code-correctness, LOW, "carry all it asks" carries work already done: fixed.
- fix-proposal, LOW, held-back reasons are untrue for a ruling: fixed, the rule verb words its own reason.
- fix-proposal, MEDIUM, stencil and block disagree on an uncheckable premise: fixed, merged with the correctness finding.
- fix-code-consistency, MEDIUM, no disposition for a narrowed finding of another class: fixed differently.
  The proposed `fixed` was left out, and `deferred` added for a ruling that leaves no change to make.
- fix-code-consistency, LOW, held-back reasons: fixed, merged with the fix-proposal finding.
- fix-code-consistency, LOW, unwrapped help text: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
