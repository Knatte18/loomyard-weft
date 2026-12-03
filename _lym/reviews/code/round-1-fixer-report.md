---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed sentence \"Making any other task, such as a motif task or a project, stays the operator's call\" still forbids the Sketch promotion, since promoting a Sketch is what makes its task (internal/boardengine/doc.go, Sketch section). The line before it now names the merge task and that promotion as the makings beside triage, followed by the proposed sentence."
  - id: F5
    disposition: fixed
---

## Changes

- F1 (`cda59db7a`): both operator-only rules under Notes in `internal/heddleengine/board-policy.md` name the orch's full-autonomy exception.
- F2 (`017941337`): removed the `measureOneHost` constant and its two row entries from `internal/darnengine/spec_test.go`, restored the group comment, and recorded a `Loosened-Check` trailer.
  Removed the matching line from the Tests section of `_lym/landing/summary.md`.
  No test or assertion was added or changed, so nothing was red-checked.
- F3 (`f2cf8549d`): `boardPolicySkillDescription` names the exception.
  The only test reading it, `internal/heddleengine/render_test.go`, builds its expectation from the constant.
- F4 (`d29facdf1`, fixed differently): `contracts/orchrole/role-autonomy.md` reads "Beyond a merge task and the promotion under A Sketch a motif run left, this is the one place you make a task."
  and then the proposed sentence. The reviewer's replacement of the second sentence alone was not enough, for the reason in the frontmatter.
- F5: `_lym/landing/summary.md` Blast radius is `instructions`.
- Self-check follow-up (`9871f4cf5`, subject id S2): the Tasks section of `board-policy.md` names the orch's Sketch promotion under autonomy as a second exception,
  the go-ahead rule and the Notes cross-reference follow, and the skill description says "bar the orch's exceptions under autonomy".
- `_lym/landing/summary.md` describes the changes above; `lym loom validate-description` answers ok.

Gate: `lym gate test` over `heddleengine`, `darnengine`, `orchengine` and `dobbyengine`, run after the last edit: 1755 passed, 0 failed, 4 skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency: no findings. Its note on `contracts/orchrole/orch-role.md:500-504` it marked outside the rubric's scope.
- fix-affected-set, LOW, `plugins/ly/skills/board/SKILL.md:229-232` states the operator-only rule with no exception: disputed (premise false).
  The sentence sits under "Tasks from a run session" as the reason a run session cannot make a task, and line 230 exempts the orch roles from that rule.
- fix-affected-set, LOW, the board policy names triage as the only exception while the orch also promotes a motif run's Sketch: fixed.

## Disputed

No review finding is disputed. The one disputed self-check finding is under Self-check.

## Deferred

None.

## Rulings

None.
