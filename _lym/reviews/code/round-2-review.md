---
verdict: BLOCKING
findings:
  - id: F13
    severity: BLOCKING
    class: design
    location: internal/stopclass/actions.go#ActionAdopt
    summary: "At full the adopt row and the cancel row now give the orch `lym adopt` and `lym batten cancel` (orch, reports), but the autonomy module's run-notice and chase instructions, which reach the orch only at halts and full, still class an owner halt, any takeover of a run onto this machine and giving a run up as knock-offs to relay to the operator and hold (contracts/stencils/autonomy/autonomy-kind-run-notice.md:5 and :7, contracts/stencils/autonomy/autonomy-kind-chase.md:4); the orch follows the module's instruction, so at full it stops to ask on cells the table gives it, the two-rule-sets disagreement the task exists to remove."
    fix: "Leave both rows in internal/stopclass/actions.go as they are; change the two module stencils. In contracts/stencils/autonomy/autonomy-kind-run-notice.md replace line 5 \"1. An owner halt or any takeover of a run onto this machine.\" with \"1. An owner halt or any takeover of a run onto this machine, where the adopt row of the table `lym beam autonomy` prints reads `operator` at the level it prints.\" and replace line 7 \"3. Giving a run up with `lym batten cancel`.\" with \"3. Giving a run up with `lym batten cancel`, where the cancel row of that table reads `operator` at that level.\" In contracts/stencils/autonomy/autonomy-kind-chase.md line 4 replace \"A stall is a knock-off when it is an owner halt, a scope change, giving a run up, a step only the operator can take outside lym,\" with \"A stall is a knock-off when it is a scope change, a step only the operator can take outside lym,\" and add after line 5 the line \"An owner halt, or giving a run up, is a knock-off where the adopt or cancel row of the table `lym beam autonomy` prints reads `operator` at the level it prints.\" No test pins these stencil lines (grep of every _test.go under internal and contracts for the class wording finds none)."
  - id: F14
    carries: F12
    severity: LOW
    class: decision
    location: internal/stopclass/actions.go#ActionAcceptHeld
    summary: "The accept-over-a-BLOCKING-finding row stays held at full; the record's Rulings section already holds arbiter ruling arbiter-r1-952e81 keeping that cell held, but no added entry settles the held finding, so the format's rule carries it."
    fix: "No change to the target. Two choices for the run's parent: accept the cell as held at full, which the record's ruling arbiter-r1-952e81 (\"Keep ActionAcceptHeld's full cell held\") already does, with the follow-up note autonomy-levels-followup-952e81 tracking it; or change the row's full cell to VerdictOrch with reports true in internal/stopclass/actions.go, update its row in TestDecide_ActionRows in internal/stopclass/stopclass_test.go, and re-render the block between the lym:autonomy-table markers in docs/overview.md."
prior:
  - id: F1
    status: resolved
    answer: The capacity row now reads orch at halts with the text naming only beam.max_runs and beam.gate_host, and TestDecide_ActionRows pins it.
  - id: F2
    status: resolved
    answer: The profile row names only beam.autonomy and stays operator; the new ActionProfileTriageKeys row reads orch, reports at full, pinned in TestDecide_ActionRows.
  - id: F3
    status: resolved
    answer: Both internal/boardcli/cli.go:531 and the refusal in internal/boardengine/queue.go:129 carry the levelled wording.
  - id: F4
    status: resolved
    answer: The help and the change description both say it runs from the prime or a beam, which battencli.ResolveBattenPrime enforces.
  - id: F5
    status: resolved
    answer: The role keeps an adopt's runs paused until the operator's go, and at full after an orch-decided adopt until the adopt's check is green, then resumes per the resume row; dropping the report clause matches ActionResume, which carries no report.
  - id: F6
    status: resolved
    answer: The triage instruction now has the note given its project or profile wide and reported; role-triage.md was levelled to match.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: open
    answer: The record's Rulings section holds arbiter-r1-952e81 keeping the cell held, but the round lists no added entry, so the format's rule for a held finding carries it as F14.
---

### [BLOCKING] Module knock-off classes contradict the adopt and cancel cells at full

**Location:** `internal/stopclass/actions.go#ActionAdopt`, with the broken text in `contracts/stencils/autonomy/autonomy-kind-run-notice.md:5`, `:7` and `contracts/stencils/autonomy/autonomy-kind-chase.md:4`.

**Issue:** The diff moves `ActionCancel` and `ActionAdopt` to `orch, reports` at `full`, and round 2 rewrote the adopt row's text (F11).
The `autonomy-route` row sends run notices and chases to the module at `halts` and `full`, and the module mails the orch the run-notice or chase instruction.
That instruction's knock-off list still names "An owner halt or any takeover of a run onto this machine" and "Giving a run up with `lym batten cancel`", and the chase instruction names "an owner halt" and "giving a run up".
A knock-off is relayed to the operator and the run held.
The orch role makes the module's instruction the exception that wins over its own rules, so at `full` the orch relays and waits on exactly the steps the table now gives it.
At `halts` both rows read `operator`, so the lists are right there; the fix conditions them on the table's cell instead of dropping them.
This is the record's Seen case, the module's forwards and the table disagreeing, and the operator's decision that at `full` the orch never stops to ask on a cell the table gives it.

### [LOW] Accept over a BLOCKING finding stays held at full (carries F12)

**Location:** `internal/stopclass/actions.go#ActionAcceptHeld`

**Issue:** Carried because the format resolves a held finding only by quoting a listed added entry, and the round lists none.
The record's `## Rulings` section already holds `arbiter-r1-952e81`, which keeps the cell held and files the follow-up note.
The rubric says a finding a ruling settles is not raised again; the round's prior-findings rule says to carry it.
The two conflict, and this review follows the prior-findings rule, so the parent can close it against the ruling with no change to the target.

## Focus verdicts

- **Table rows.**
  Each row's `off`, `halts` and `full` cells match the record:
  `operator` at `off` everywhere the orch would otherwise act,
  `full` handing the orch every listed kind except setting `beam.autonomy` and ending a pull request's review, the latter as `PATTERN-landing` requires.
  `beam.max_runs` and `beam.gate_host` now read `orch` at `halts` under both the capacity row and the per-worktree row.
  The profile-with-triage-keys row and the set-triage-keys row agree at every level.
  `TestDecide_ActionRows`, the overview block and the renderer agree: `lym gate test ./internal/stopclass ./internal/beamcli` passed tier0, 60 passed, 0 failed.
  Below this round's bar, as it is not BLOCKING:
  a hub-wide gate farm key (the `gate` module is hub-wide, `internal/configreg/configreg.go:170`) still fits both "set a capacity key, such as …" (`orch, reports` at `halts`) and "set any other hub-wide config key" (`operator` at `halts`), since the row's "such as" leaves capacity undefined;
  and at `halts` the capacity row asks a report that the per-worktree row, which also covers `beam.max_runs`, does not.
- **Adopt.**
  At every level an adopt the operator decided keeps its runs paused until the operator says go.
  At `full` an adopt the orch decided keeps them paused until the adopt's check is green, then each resumes as the resume row gives it (`orch` at `full`).
  That agrees with `ActionResume`, with `ActionAdopt`'s "never `--take-hold`", and with the shell guard's `adopt-take-hold` row (`internal/shellguard/rows.go:786`).
  The role holds no defect; the module's knock-off lists are F13.
- **Shipped texts.**
  Beyond F13, unlevelled operator-only rules remain on lines this round did not change, so they fall below the incremental bar:
  `contracts/orchrole/orch-role.md:258` (the lane), `:264` (`parked`) and `:116` (the hand-pass resume, "only on the operator's word or after judging the stop", which also lets the orch resume at `off`, where the resume row reads `operator`);
  and the run-agent texts that give "only the operator decides what becomes a task" as their reason (`contracts/stencils/loom/loom-template-discussion.md:122`, `loom-template-plan.md:67`, `loom-rubric-discussion-review.md:75`, `loom-rubric-plan-review.md:151`, `contracts/stencils/darn/darn-template-write.md:103`, `internal/boardengine/taskguard.go:48`, `internal/boardengine/intakeguard.go:178`).
  Their rule for a run agent holds at every level, but the reason is false at `full`.
- **`lym beam autonomy`.**
  It runs from the prime or a beam, as its help, the change description and the overview say, and as `battencli.ResolveBattenPrime` enforces.
  The overview's beam entry and `internal/beamcli/doc.go` list it.
  The beam group's own help (`internal/beamcli/cli.go:39-48`) omits it from its Short and from its sentence on where each verb runs: a LOW gap, below this round's bar.
