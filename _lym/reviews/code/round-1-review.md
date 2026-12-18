---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:239
    summary: "The Holding a run section still has the orch post an `[operator] held <slug>:` line to Slack and keep every hold until the operator's word, and Reaching Slack still lists a held line, while the new Settling a run's stops section has the orch settle stops in the operator's place and report each hold in its pane."
    fix: "In contracts/orchrole/orch-role.md, rewrite the body of `## Holding a run` to: hold a run with `lym tender pause <slug> --hold \"<note>\"`, the note saying why, and report the hold in your pane with the stop and your reason; lift your own hold with `lym tender resume <slug>` once its cause is settled, and leave a hold the operator set until the operator's word. Delete the sentence that posts the `[operator] held <slug>:` line. In `## Reaching Slack`, drop \"a held line\" from the list of lines Slack carries. In the Knock-offs paragraph, change \"the run at its halt or held round\" to \"the run at its halt\". Unverified: the comments at internal/dobbyengine/state.go:163 and internal/dobbyengine/operatorposts.go:1, which a lens reported describe an orch's held line, were not read; update them where they describe that line."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: contracts/orchrole/role-run-calls.md:22
    summary: "The diff drops the orch's option to ask the operator for a whole tmux-tier run. No goal point asks for that change, and a run that needs the whole tier now has no route to the one person who can run it."
    fix: "In contracts/orchrole/role-run-calls.md, restore the line after the tmux-tier rule to its base wording: `ask the operator for that run, or name the package's or the one test's run that counts as the proof.`"
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:62
    summary: "The Merge danger section calls the door two-way, but the diff changes what `beam.autonomy` means, and what an absent `blocking_escalates` on a Bouncer row means. The blast radius `runs` also names less than the diff can break: the orch's role text and every dobby line the autonomy module now mails at every level."
    fix: "In _lym/landing/summary.md, under `## Merge danger`, change `**Door:** two-way` to `**Door:** one-way` and `**Blast radius:** runs` to `**Blast radius:** hub`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-gate-hold.md:4
    summary: "The rewritten gate-hold fragment names `lym tender pause --hold` without the run's slug. It also adds orch instructions that no decision asks for, such as telling the agent through creel; orch-role.md's `[dobby notice]` text does not give them."
    fix: "Replace the fragment's body with three lines. The first: a gate slot a run has held past its bound, so other runs' gates wait for it. The second: the line names the holder's process tree and any process outside it that carries its marker, and you decide what to end. The third: hold the run with `lym tender pause <slug> --hold \"<note>\"` when it does not move, the note naming the gate and what you saw. Drop the creel line and the line that ends the one that hangs."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/glossary.md:45
    summary: "The settlement table entry still says the table decides per stop class or action and autonomy level, but a stop class's verdict is now the same at every level, as docs/overview.md's Autonomy section now says."
    fix: "In internal/heddleengine/glossary.md, change the settlement table entry's definition to: the one table in lym that decides, per stop class, whether lym, the orch or the operator settles a stop, the same at every autonomy level, and, per action and autonomy level, who takes the action. Keep the `Never: rule book, policy.` clause."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/held.go#retryHeld
    summary: "A relay record an older build wrote, holding an owed hold over an escalated held round, is now retried with no check of the round. The hold can land on a run whose round has moved on."
    fix: "In internal/autonomyengine/held.go, add to heldHalt a field `Escalated bool` with tag `json:\"escalated,omitempty\"`, commented as an older build's hold over an escalated round, which this build never writes. In retryHeld, delete such an entry from the relay record through m.updateRecord instead of calling payHold on it."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: internal/arbiterstop/readers_integration_test.go
    summary: "Deleting TestNewReaders_ReadTheTaskWorktree also drops its check that NewReaders' EscalationFacts finds no escalation at a row that is no Bouncer. That behaviour stays, no other test calls NewReaders, and the commit's Loosened-Check trailer names only the removed level reader."
    fix: "Restore internal/arbiterstop/readers_integration_test.go as one tier-1 test. It builds the task worktree with hubforge.CopyHub and lymcwd.Resolve as before, calls NewReaders(location), and asserts that EscalationFacts(\"Plan-Write\") returns not found and no error. Drop the beam.yaml write and the AutonomyLevel assertion. Unverified: that the restored test fails once the reader's not-a-Bouncer branch is broken."
---

### [MEDIUM] orch-role.md still has the orch post a held line and wait for the operator on its own holds

**Location:** contracts/orchrole/orch-role.md:239

**Issue:** D3 has the orch settle every stop of a run it parents in the operator's place, and report each hold in its pane.
The new `## Settling a run's stops` section says so.
`## Holding a run` still says to post a line opening `[operator] held <slug>:` and to keep the run held until the operator's word.
`## Reaching Slack` still lists "a held line" among the lines Slack carries.
The orch reads two contradicting rules for the same step, and the Slack held line is the output of the `held` verdict that D3 removes.

### [MEDIUM] role-run-calls.md drops the operator route for a whole tmux-tier run

**Location:** contracts/orchrole/role-run-calls.md:22

**Issue:** At the base, the orch had two choices for a call that needs a whole tmux-tier run: ask the operator for that run, or name a package's or one test's run as the proof.
The diff keeps only the second.
No goal point asks for that.
A whole run of the tmux tier is refused to a run's agents, so the operator is the one way to get it.

### [MEDIUM] The change description's merge danger understates the door and the blast radius

**Location:** _lym/landing/summary.md:62

**Issue:** The rubric makes a `two-way` door a finding when the diff changes what a config setting means.
After this diff, `beam.autonomy` no longer decides whether the arbiter, the stall chain, the knock-off post, the relay or the landing re-run run, and the template comment for `beam.autonomy` was rewritten to match.
A Bouncer row without `blocking_escalates` now escalates where it accepted before.
The blast radius `runs` also leaves out the orch's role text, and every dobby line the autonomy module now mails at every level.

### [LOW] The gate-hold fragment names the pause command without a slug and adds untraced rules

**Location:** contracts/stencils/autonomy/autonomy-kind-gate-hold.md:4

**Issue:** The old fragment held the held-round rule that D3 removes, so a rewrite was forced.
Its replacement says `lym tender pause --hold`, which needs the run's slug.
It also adds steps, such as ending the hanging process and telling the agent through creel, that neither a decision nor orch-role.md's `[dobby notice]` text gives.

### [LOW] The glossary's settlement table entry still ties stop classes to the level

**Location:** internal/heddleengine/glossary.md:45

**Issue:** `stopclass.Settle` takes no level after this diff, and docs/overview.md now says the table decides per stop class the same at every level.
The glossary entry still says per stop class or action and autonomy level.

### [LOW] An older build's owed hold over an escalated round is retried blindly

**Location:** internal/autonomyengine/held.go#retryHeld

**Issue:** The base build re-read an escalated round before it retried an owed hold, and dropped the halt once the round no longer read as held.
This diff removes that field and that check.
A relay record left by an older build with `"escalated":true,"hold_owed":true` now holds its run on the next tick, even after the run has moved on.

### [LOW] Deleting the NewReaders test drops a check of behaviour that stays

**Location:** internal/arbiterstop/readers_integration_test.go

**Issue:** The deleted test asserted two things.
The first is the task worktree's autonomy level, which this diff removes.
The second is that `EscalationFacts` finds nothing at a row that is no Bouncer, and that behaviour remains.
No remaining test calls `NewReaders`: a search for `NewReaders(` across the test files finds no caller.
The commit's `Loosened-Check:` trailer gives the removed level reader as its cause, which does not cover the second assertion.

## Rejected

- Code-scope's LOW finding on the hold note naming the operator's step is no scope gap: the added entry "Operator-only steps at full reach the operator" has the run held with that step as its reason.
- The `Loosened-Check:` trailers that give no measured cause are not loosened checks. The removed assertions pinned level-gated behaviour that the amended entry removes, not a loosened tolerance on behaviour that stays.
- `classOf` places the operator-step case ahead of `lymClassOf`, unlike the record's D3 text. The record's Decisions section is not the measuring stick, and the Goal names only the class and its test rows. The diff's order keeps the operator-step class on a refused start that also carries a transient class.
- `TestPrompt`'s new assertions on the arbiter stencil's rule order are not a test-economy breach: the record's acceptance criterion asks for that check.
- The level argument that `IntakeDeps.Post` and `TriageDeps.Post` still carry is not dead: the dobbyengine intake tests assert the level a line is drawn at (`internal/dobbyengine/intake_test.go:91`), and the change description keeps it as a stated choice.
