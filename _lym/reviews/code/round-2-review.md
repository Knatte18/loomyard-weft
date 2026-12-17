---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: decision
    location: contracts/specs/beam-triage-spec.md:1
    summary: The shared triage instruction, the verb lym beam triage-rules and the PATTERN rule on shared job texts trace to no goal point; the parent's arbiter ruled to keep them, but no added entry settles the held finding.
    fix: "Leave the code in place and defer this finding to the run's parent; no fixer work. The arbiter's ruling of 2026-12-17 on F2 already reads: \"Keep the single triage instruction (contracts/specs/beam-triage-spec.md), its verb lym beam triage-rules, the PATTERN-stencil-ownership line and the shared job texts rule.\" The code matches that ruling: the spec, the verb in internal/beamcli/cli.go#triageRulesCmd, the PATTERN.md line and the Shared job texts section of pattern/PATTERN-stencil-ownership.md are all present. The two choices left to the parent: accept the ruling as settling the finding, or record an Added after Discussion entry naming the change so the held finding resolves by its title."
prior:
  - id: F1
    status: resolved
    answer: triageAgentWrites now takes the profile from lym board entry-types bounded to light or solid, escalates any other profile to the orch, and opens the motif write only for a note the rule set makes a motif task and never a bug or enhancement note without a motif_reason.
  - id: F2
    status: open
    answer: Held by the parent and no added entry settles it; the arbiter's ruling keeps the work, so it is carried as F1 with no fixer work.
  - id: F3
    status: resolved
    answer: recurringTaskFields copies motif_reason, recurGuardedFields lists it, fileRecurringTask refuses an unreasoned filing naming the note's slug, and recur_test.go holds both the reasoned filing and the refused one.
  - id: F4
    status: resolved
    answer: judgeTriageCreate refuses an unreasoned motif task when the prior note or any folded note carries bug or enhancement, whatever labels the write leaves; the rows MotifTaskOfARelabelledBugNote and MotifTaskFoldingABugNote hold it, and checkTriageStrand runs before checkMotifReasons so each row reaches the triage refusal its name says.
  - id: F5
    status: resolved
    answer: The way forward is chosen by runAgent; a run's agent is told to leave the entry and report to the orch, and both refusals name lym board entry-types. The fixer's wording fits an edit of an existing task.
  - id: F6
    status: resolved
    answer: storedRecordStartRefusal, raddleStartRefusal and noStoredRecordStartRefusal each name the motif_reason a bug or enhancement entry needs, and their whole-text expectations are updated.
  - id: F7
    status: resolved
    answer: Making a task now holds for both readers; the promote and merge-then-promote moved to The orch, and The triage agent names its one create write and the outsider_text read before it.
  - id: F8
    status: resolved
    answer: judgeIntakeAdd refuses a new note carrying motif_reason and names it in the refusal; judgeIntakeChange already refuses the field on an existing note, since replayFields now lists it.
  - id: F9
    status: resolved
    answer: The run-agent branch refuses any difference in MotifReason, and the row a run agent clears a stated reason holds it.
  - id: F10
    status: resolved
    answer: entry-types is in the board list of lymReadOnlyAllowed, with a passing board_entry_types row.
  - id: F11
    status: resolved
    answer: docs/overview.md names lym board entry-types and the refusal in the board section and takes the triage agent's recipe and profile from the rule set; internal/dobbyengine/doc.go points at both verbs.
  - id: F12
    status: resolved
    answer: SKILL.md says only what motif_reason holds, and the profiles Long text points at lym board entry-types.
  - id: F13
    status: resolved
    answer: The carrier list in pattern/PATTERN-heddle-instructions.md names a spec under contracts/specs printed by its own verb.
  - id: F14
    status: resolved
    answer: The scopeChanged comment lists MotifReason, and the function compares no such field.
---

### [MEDIUM] The shared triage instruction is held by the parent with no added entry

**Location:** `contracts/specs/beam-triage-spec.md:1`
**Issue:** Round 1's F2 was held by the parent.
The arbiter's ruling keeps the single triage instruction, its verb, the PATTERN-stencil-ownership line and the shared job texts rule, and the code matches it.
This round's prior-findings rules let a held finding resolve only by quoting an added entry's title, and the record has no added entry, so the finding is carried as a `decision` for the parent.
The rubric's rule that a ruling settles a finding points the other way; this round follows the narrower prior-findings rule and leaves the call to the parent.

## Rejected

These were seen this round and not raised: an incremental round raises a new finding only at BLOCKING and only on a changed hunk, and none of these reaches that.

- `internal/boardengine/arrasrelease.go#checkArrasReleases` is outside the changes file and was not touched by the diff.
  Its refusal still offers `lym board upsert '{"slug":"<slug>","recipe":"motif"}'` as the way forward for an arras task with no stored record.
  For a bug or enhancement task, `checkMotifReasons` refuses that write, as it did the three start refusals F6 fixed.
  It is a MEDIUM gap of the same kind as F6; the parent may file it as a board note.
- `checkMotifReasons` judges the labels the write leaves.
  A write by any session that drops the bug or enhancement label and moves the task to motif in one step passes with no reason.
  The triage guard closes this for the triage strand alone.
  A run's agent can still make that edit on an existing task it may write. This is MEDIUM at most.
- The run-agent refusal in `internal/boardengine/motifreason.go` says only the operator or an orch gives a motif_reason.
  The code refuses only sessions `IsRunAgentSession` names, so a session with no slug, such as the board agent, may also give one.
  The goal's rule, that no run agent may give a reason, holds. Only the message overstates who may, which is LOW.

The changed packages build and pass `go vet` on this tree.
