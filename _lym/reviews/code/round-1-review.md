---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    location: plugins/ly/skills/board/SKILL.md:283
    summary: The ly:board skill keeps its own copy of the intake rule set's sentence that a waiting issue stays off the board and that import, and close from the intake agent's strand, refuse it.
    fix: "In plugins/ly/skills/board/SKILL.md, replace the bullet that opens 'An issue that waits for the operator's vetting, as the intake rules say, stays off the board:' and its next line ('`import` refuses it, and from the intake agent's strand `close` does too.') with one line that keeps only the verb mechanics, for example: '- An issue that waits for the operator's vetting, as `lym board intake rules` says, is refused by `import`, and by `close` from the intake agent's strand.' Keep the following lines about the strand's `list`, `start` and `vetted_comments` unchanged. contracts/specs/board-intake-spec.md:17 stays the one statement that the issue stays open on GitHub and off the board."
    origin: lens:code-scope
  - id: F2
    severity: LOW
    class: consistency
    location: contracts/orchrole/orch-role.md:393
    summary: The orch role points at the board policy's `user` note rule by description, but that rule now stands in board-policy-notes-spec, and the pointer names neither the verb nor the spec as PATTERN-one-job-text requires.
    fix: "In contracts/orchrole/orch-role.md:393, replace 'as the board policy's `user` note rule says' with 'as the `user` note rule of `lym board policy notes` says'."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: consistency
    location: pattern/PATTERN-autonomy-table.md:42
    summary: The rule that no prose restates a cell of the settlement table names only the orch's role text and the board-policy skill, while the rules naming rows now stand in the board policy's topic specs and the intake spec.
    fix: "In pattern/PATTERN-autonomy-table.md:42, change 'The orch's role text and the board-policy skill restate no cell of the table;' to 'The orch's role text, the board-policy skill, the board policy's topic specs and the intake spec under contracts/specs restate no cell of the table;'. Leave the rest of the rule unchanged."
    origin: lens:code-affected-set
  - id: F4
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:57
    summary: The change description's blast radius names `board`, but the diff also moves the build ban out of every engine's edit directive into the agents-file entry every agent's instruction file carries, so a mistake there reaches every agent.
    fix: "In _lym/landing/summary.md, change the line '**Blast radius:** board' to '**Blast radius:** agents'."
    origin: handler
  - id: F5
    severity: NIT
    class: consistency
    location: contracts/specs/specs.go:125
    summary: The five new spec-name constants each say only that they name another symbol, which leans on that symbol and departs from the file's own form for such constants.
    fix: "In contracts/specs/specs.go, rewrite each comment in the board-policy name const block in the file's form, for example '// BoardPolicyNotesSpecName is the registered name of the board policy's notes topic, which a reader passes to stencilstore.', and likewise for the tasks, benches, operator-word and session topics."
    origin: handler
---

The diff makes the change the board entry asks for.
The board policy is split into five topic specs that `lym board policy <topic>` prints, and the skill is now only an index.
The two rules it cuts are enforced in code: `checkUserLabel` in `internal/boardengine/userstep.go` refuses a task with the `user` label, and `RunLockedError` in `internal/boardengine/runlock.go` refuses a scope edit of a held entry and names the note as the way forward.
Jobs 18, 19 and 22 each stand in one text: the intake spec, the operator-word spec and the shipped `lym-build-places` entry.
Their old copies point at those texts, and phrase rows guard against new copies.
The registry, its tests, the settlement table's enforcement paths and the overview table all agree.
The correctness lens ran every new branch and found no defect.

### [LOW] The ly:board skill restates the intake rule set's off-the-board rule

**Location:** plugins/ly/skills/board/SKILL.md:283
**Issue:** `board-intake-spec.md:17` says that an issue waiting for vetting "stays open on GitHub and off the board: `import` refuses it, and from the intake agent's strand `close` does too."
The skill keeps the same clause word for word, after its pointer to the rules.
The goal asks that a skill hold no copy of content another reader needs.
The refusals are verb behaviour the skill may keep, but the off-the-board statement is the rule itself.

### [LOW] The orch role's `user` note pointer names no verb or spec

**Location:** contracts/orchrole/orch-role.md:393
**Issue:** The line reads "keep the step on the board as the board policy's `user` note rule says".
That rule now stands only in `board-policy-notes-spec`, which `lym board policy notes` prints.
PATTERN-one-job-text requires a pointer to name the fragment, the verb or the spec, so that a search for a renamed one finds it.

### [LOW] PATTERN-autonomy-table's no-restating rule misses the new specs

**Location:** pattern/PATTERN-autonomy-table.md:42
**Issue:** The rule binds only "The orch's role text and the board-policy skill".
The rules that leave a step to the operator and name a row now stand in `contracts/specs/board-policy-*-spec.md` and `board-intake-spec.md`, so the rule document no longer covers the texts it was meant to bind.

### [LOW] Blast radius names less than the diff can break

**Location:** _lym/landing/summary.md:57
**Issue:** The diff removes the build ban from both engines' `edit-directive.md` and from `orch-role.md`.
It now reaches agents only through the `lym-build-places` entry of the `agents-file` target.
A fault there affects every spawned agent on either engine, not only the board.

### [NIT] Spec-name constants lean on another symbol

**Location:** contracts/specs/specs.go:125
**Issue:** Each of the five new constants reads "<Name> names <OtherSymbol>."
Scribe's comment rule asks a comment to stand alone without another named symbol.
Every other spec-name constant in the file says "is the registered name of … which a reader passes to stencilstore."

## Rejected

- The scope lens's NIT on `contracts/stencils/beam/beam-template-intake.md`, about "holds text from an account the hub does not trust": the clause tells the intake agent why the listed issue is untrusted data, not how vetting works, and the stencil points at the spec's section for the agent's handling. It is no copy of a rule.
