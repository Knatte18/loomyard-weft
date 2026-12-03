---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/board-policy.md:14
    summary: Two Notes rules still say only the operator bundles notes and changes the board, contradicting the full-autonomy triage exception the Tasks section states
    fix: "In internal/heddleengine/board-policy.md, scope both unscoped operator-only rules in the Notes section to the Tasks exception, as the diff already did for the go-ahead rule. Line 14: replace `Notes are bundled only when the operator promotes them into a task.` with `Notes are bundled only when the operator promotes them into a task, or by the orch under full autonomy, as the exception under Tasks says.` Lines 24-26: replace `change the board only after the operator decides.` with `change the board only after the operator decides, bar the orch's full-autonomy triage under Tasks.`"
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/darnengine/spec_test.go#measureOneHost
    summary: measureOneHost is a new assertion on static stencil prose that both fragments carry unconditionally, which the Test economy rule forbids
    fix: "In internal/darnengine/spec_test.go, delete the `measureOneHost` constant and remove `measureOneHost` from the `wantInPrompt` lists of the rows `first spawn renders the prior-work token as none` and `a cold fixer on the verify gate has the writer and its subagents run no gate`. Restore the constant group's doc comment to its base form: `// One keeps the calls out of every subagent;` then `// the other names how a stopped run with no parent gets them allowed and resumes.`"
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/target.go#boardPolicySkillDescription
    summary: The board-policy skill's listed description still sums the policy up as propose-and-wait and release only on a named go-ahead, with no word of the full-autonomy exception
    fix: "In internal/heddleengine/target.go, change the description's phrase `propose bundles and wait for approval, release only on a named go-ahead, ` to `propose bundles and wait for approval, release only on a named go-ahead bar the orch's full-autonomy bug triage, `. Unverified: whether any test asserts the description's exact text; grep internal/heddleengine for `boardPolicySkillDescription` and the old phrase before the change."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: contracts/orchrole/role-autonomy.md:151
    summary: "\"Every other task, such as motif or project work, stays the operator's call\" reads as forbidding the orch's own promotion of a motif run's Sketch to its raddle run, which the same file tells it to do"
    fix: "In contracts/orchrole/role-autonomy.md line 151, replace `Every other task, such as motif or project work, stays the operator's call.` with `Making any other task, such as a motif task or a project, stays the operator's call.` so the sentence covers making tasks only and leaves the Sketch follow-up under `## A Sketch a motif run left` in force."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:47
    summary: "The Merge danger blast radius `orch` names less than the diff can break: it also changes every darn writer's Step 4 stencil and the dobby's triage line"
    fix: "In _lym/landing/summary.md, under `## Merge danger`, replace `**Blast radius:** orch` with `**Blast radius:** instructions`."
---

### [MEDIUM] Board policy's Notes rules contradict the full-autonomy exception

**Location:** `internal/heddleengine/board-policy.md:14`, and `:24-26`

**Issue:** The board entry asks the board policy to say that under `full` the orch bundles and releases bug notes itself.
The diff states the exception under Tasks and scopes the go-ahead rule with "Outside that exception".
Two Notes rules stay unscoped.
Line 14 says "Notes are bundled only when the operator promotes them into a task".
Lines 24-26 say "change the board only after the operator decides".
The orch's triage merges and promotes notes on its own (`contracts/orchrole/role-autonomy.md:158-167`).
A session reading the policy top to bottom meets an absolute operator-only rule before the exception,
which is the conflict that made the orch stop for approval in the first place.

### [LOW] New assertion on static stencil prose

**Location:** `internal/darnengine/spec_test.go#measureOneHost`

**Issue:** Both make-change fragments carry the host-pin sentence unconditionally in Step 4.
Which fragment renders is already pinned by `ungatedTestStep` and `gatedNoGateStep` in the same rows.
`measureOneHost` therefore checks only that the prose was typed, which the rubric's Test economy bullet names as a finding.

### [LOW] Skill description still says release only on a named go-ahead

**Location:** `internal/heddleengine/target.go#boardPolicySkillDescription`

**Issue:** A session's skill listing shows this description to summarize the policy.
It still reads "propose bundles and wait for approval, release only on a named go-ahead", with no word of the exception the policy now spells out.
That summary pulls the orch toward the propose-and-wait behaviour the task removes.

### [LOW] "Every other task" sentence overreaches into Sketch promotion

**Location:** `contracts/orchrole/role-autonomy.md:151`

**Issue:** The new sentence follows "This is the one place you make a task".
Read on its own, "motif or project work stays the operator's call" also covers promoting a motif run's Sketch to its raddle run.
The same file's `## A Sketch a motif run left` (line 203) tells the orch to do exactly that itself.
The board entry asks only that larger calls stay with the operator, not that the existing Sketch follow-up be withdrawn.

### [LOW] Blast radius names only the orch

**Location:** `_lym/landing/summary.md:47`

**Issue:** The diff changes the orch's role file, the board policy every board-keeping session reads,
the Step 4 measurement rule of every darn writer's prompt, the dobby's triage line and creel's Slack slug parser.
A wrong change breaks darn writers' measurements as readily as the orch, so `orch` names less than the diff can break.
The `two-way` door holds: no format another binary reads changes, since the hub event's slug field already existed and `released` only fills it.

## Rejected

- code-affected-set finding 3 (`released` lacks a named constant beside `HeldPhrase` in `internal/slackengine/severemention.go`): `slackKindPhrases` held literals for every kind at the base, and `internal/slackengine` imports `internal/creelengine`, so creel cannot use those constants without an import cycle; a `ReleasedPhrase` declared there would have no reader, since only creel's parser reads the released line.
