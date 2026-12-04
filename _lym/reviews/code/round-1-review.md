---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/run.go#tmuxTierRefusal
    summary: The new texts claim no agent session starts a whole tmux-tier run and only the operator's own shell makes it, yet a run agent's `lym gate test --gate finalize` or `--gate adopt` runs tier2 over scope all on this hub, since a --gate key is never refused.
    fix: "Narrow every new claim to the limit the gate enforces: a run agent's call that lists the tmux tier through --tier or --upto and names no package. In internal/gatecli/run.go tmuxTierRefusal, replace \", and no agent session starts that, on this machine or the farm\" with \", and a run agent's call of it is refused on this machine and the farm alike\", and replace \"ask your parent to have the operator run it from a shell outside every agent session\" with \"ask your parent for it\"; update the doc comment above it (drop \"names the operator's own shell as the one place a whole run of the tier is made\", say instead that it names the parent as the way to a whole run) and the wantRefusal literal in internal/gatecli/cli_test.go TestTmuxTierRefusal to the new string. In internal/gatecli/doc.go, change \"For a whole run of the tier it names the operator's own shell, reached through the agent's parent.\" to \"For a whole run of the tier it names the agent's parent.\" In contracts/orchrole/orch-role.md:167, internal/loomcli/decision.go (the add help paragraph at 2262-2266) and contracts/stencils/loom/loom-rubric-code-review.md:59, replace \"refuses that run to every agent session ... and only the operator's own shell makes it\" with \"refuses a run agent's --tier or --upto call of that tier that names no package, on the farm too\", keeping each text's alternative proof. Do not name the --gate keys as a way to a whole run."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: contracts/stencils/loom/loom-rubric-code-review.md:58
    summary: The new Do-not-flag bullet silences a whole-tier requirement the answer key itself records, which contradicts the rubric's Scope against the answer key rule and leaves the issue's own case (a decision entry backing the ask) no way to reach the parent.
    fix: "Append one sentence to the bullet \"A fix that needs a whole run of the tmux tier.\" in contracts/stencils/loom/loom-rubric-code-review.md, after \"A finding asking for tmux-tier proof names the package to run, or the one test, instead.\": \"When the answer key itself asks for that run, raise one finding of class `decision` naming the run, so it reaches the run's parent, who has it made outside the run or rules which package's or test's run counts as the proof.\""
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:168
    summary: "\"Ask the operator for that run\" has no route under autonomy full, where the next line says no question goes to the operator and role-autonomy.md names nothing in its place for this case."
    fix: "In contracts/orchrole/orch-role.md:168, change \"Ask the operator for that run, or name the package's or the one test's run that counts as the proof.\" to \"Ask the operator for that run, or name the package's or the one test's run that counts as the proof; under `autonomy: full`, always name that narrower run.\""
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-template-arbiter.md:71
    summary: The arbiter records run calls with `lym loom decision add --by arbiter` as the parent would, but its stencil never states the limit, so an arbiter can still record a call asking the run's agents for a whole tmux-tier run.
    fix: "In contracts/stencils/loom/loom-template-arbiter.md, add a bullet after the line at 71 that opens \"Record each call you make with `lym loom decision add`\": \"Record no call that asks the run's agents for a whole run of the tmux tier on a hub under the `go` scoper, since `lym gate test` refuses a run agent's call of that tier that names no package, on the farm too; name the package's or the one test's run that counts as the proof.\" Keep it consistent with the wording F1 settles on."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The blast radius `gatecli` names less than the diff can break; the diff also changes the Code-Review rubric every run's review reads and the orch role every parent reads.
    fix: "In _lym/landing/summary.md, change the line \"**Blast radius:** gatecli\" to \"**Blast radius:** stencils\". Keep \"**Door:** two-way\"."
---

### [MEDIUM] The limit's texts claim more than the gate enforces

**Location:** `internal/gatecli/run.go#tmuxTierRefusal`, with copies in `internal/gatecli/doc.go:156`, `contracts/orchrole/orch-role.md:167`, `internal/loomcli/decision.go:2262-2266` and `contracts/stencils/loom/loom-rubric-code-review.md:59`.

**Issue:** `tmuxTierRefusal` refuses only a call whose `--tier` or `--upto` lists tier 2 (`runsTmuxTier`, `run.go:409-411`); a `--gate` call carries neither flag (`flagShapeRefusal` forbids them beside `--gate`), so it passes.
The unchanged `doc.go` line right after the new lines says so: "A `--gate` key that lists the tier is not refused, since `gate.yaml` sets its scope".
This hub's `_bolt/_lym/config/gate.yaml:66-67` gives `finalize` tiers `[0, 1, 2, 4]` and `adopt` tiers `[0, 1, 2]`, both scope all, and `lym adopt check` runs the `adopt` key (`adoptcli/check.go:51,449`).
So "no agent session starts that" and "only the operator's own shell makes it" are false, and the package doc now contradicts itself.
A parent that reads the orch role takes the claim as a hard fact when it rules a finding or settles a halt.
Also checked: the alternatives each text names, a package's run and one filtered test, are calls `tmuxTierRefusal` passes (`package_target` row), and the farm fallback the design rests on holds (`placeRun`, `farmroute.go:181-202`).

### [MEDIUM] The rubric bullet drops an answer-key-backed requirement with no way to the parent

**Location:** `contracts/stencils/loom/loom-rubric-code-review.md:58`

**Issue:** The issue arose because a decision entry of the run backed the whole-tier ask.
The bullet sits under "Do not flag", so when the answer key itself asks for a whole-tier run, the reviewer drops the unmet requirement silently.
That contradicts the rubric's own "Scope against the answer key" rule, which makes a change the answer key asks for and the diff does not make a finding.
Before this change the fixer deferred such a finding to the parent; now nothing surfaces it.
The second sentence covers a reviewer's own ask, not one the record makes.

### [MEDIUM] No route for a whole-tier run under full autonomy

**Location:** `contracts/orchrole/orch-role.md:168`

**Issue:** The new line tells the parent to ask the operator, and the next line says that under `autonomy: full` no question goes to the operator and `role-autonomy.md` says what takes its place.
`role-autonomy.md` holds nothing for this case, and its severe-halt classes name GitHub and machine steps, not a test run.
The refusal sends the agent to its parent, so under full autonomy the chain ends at a parent with no stated action.

### [LOW] The arbiter is not told the limit

**Location:** `contracts/stencils/loom/loom-template-arbiter.md:71`

**Issue:** The board entry asks that no decision ask for a whole tmux-tier run.
The orch role and the add help now say so, but the arbiter records calls with `--by arbiter` from its own stencil, which states no such limit.

### [LOW] Blast radius narrower than the diff

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The diff changes the Code-Review rubric stencil, the orch role and a verb's help besides `gatecli`.
A wrong rubric bullet changes every run's review outcome, which `gatecli` does not name.
The `two-way` door holds: the diff changes no record format or config meaning, deletes nothing and pushes nothing outward.

## Rejected

- `lym loom decision replace` help lacks the limit (lens:code-affected-set): the parent records with `replace` too, and the orch role's new "Never record a call" governs every verb it records with; `replace` folds calls already recorded, so the add help and the orch role cover the writer.
- The texts omit the condition that the tier's command takes targets: a `go`-scoper hub whose tier 2 takes no targets is not this repository's shape, and F1's rewording names the enforced condition.
- The new `all_scope_of_the_tier_on_the_farm` row is redundant with `all_scope_of_the_tier`: the row pins the decision to keep the farm refused, the board entry's open choice, as one row of the existing table.
