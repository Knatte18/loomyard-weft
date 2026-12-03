---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: contracts/orchrole/role-autonomy.md:184
    summary: The three triggers for reading the board do not reliably reach the orch, so notes filed after the first full turn wait for the operator again, and the change description claims the opposite.
    fix: "In role-autonomy.md's Releasing every other note, replace the first bullet's three triggers with: read the board with `lym board list` at the start of every turn you take while `lym config beam --resolved` reads `beam.autonomy` full, whatever line woke you; take only entries whose `parent_beam` is your own worktree. Then in _lym/landing/summary.md, rewrite the Releasing-section bullet and the Design decisions bullet on wakes to say the orch reads the board on every turn it takes under full, and drop the claim that triage and landing lines already reach the orch regularly: a beam's orch gets no `[dobby triage]` line (only the prime's dobby posts it, internal/dobbyengine/doc.go:551), the line goes only while a bug note is unseen or due (internal/dobbyengine/triage.go:198-199), `beam.land_notice` defaults to off (internal/dobbyengine/template.yaml:7), and the autonomy toggle posts nothing to the orch (internal/beamcli/autonomytoggle.go:95-98)."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: contracts/orchrole/role-autonomy.md:203
    summary: Tasks made in one pass do not chain to each other, since every group is promoted before any release and depends_on names only running or released tasks, so two new tasks sharing a module label run in parallel on one package.
    fix: "In role-autonomy.md's Releasing every other note, extend the depends_on bullet at line 203 to name also each task made or released earlier in the same pass that carries one of its module labels, and apply the same to the draft-task bullet at line 206, so tasks that touch one package run one after another."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: contracts/orchrole/role-autonomy.md:205
    summary: Projects are handled two ways at once - a note kept in a draft project is promoted and released alone, since a member's set-status bypasses its project (internal/boardengine/projectrelease.go:37-38), while a draft task in a project is never released though the board entry asks draft tasks to be released alike.
    fix: "In role-autonomy.md's Releasing every other note, make one rule for a project: a draft task in a project of your own worktree, and a note promoted in such a project, is released by releasing the project with `lym board set-status '{\"slug\":\"<project>\",\"status\":null}'`, which releases all its draft members in one write, once each member qualifies as the section says; otherwise the whole project waits. Replace line 208's \"which stays the operator's call\" with that rule, change the Then-release bullet to release a project member only through its project, and update the matching Design decisions bullet in _lym/landing/summary.md. Keep \"Making a motif task, a project or a raddle split stays the operator's call\" in the opening, since releasing a project is not making one."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-autonomy.md:200
    summary: The section releases research notes without the operator, but board-policy.md:66-70 still says a bench, spike or exploration runs only on the operator's approval and that its body states an exact cap on runs, which the orch never checks.
    fix: "In role-autonomy.md's Releasing every other note, add a bullet: leave a research note whose body does not state an exact cap on runs, inputs, models, efforts and repeats by number, as `ly:board-policy` asks. In internal/heddleengine/board-policy.md's bench bullet, add that under full autonomy the orch releases one whose body states that cap, as the Tasks rule's exception says."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: contracts/orchrole/role-autonomy.md:182
    summary: A note filed before full autonomy was set is released at once when it is not a bug, while a bug note from the same time sits in the dobby's held set (internal/dobbyengine/triage.go:82-83), is never listed and so has no path to release under full.
    fix: "Two choices for the run's parent: accept that held bug notes stay the operator's while every other note is released whenever filed, and say so in role-autonomy.md's Releasing every other note; or have that section also take a bug note of your worktree that no `[dobby triage]` line has listed and whose creation is older than the last triage line, bundled as Triage of bug notes bundles."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: contracts/orchrole/role-autonomy.md:191
    summary: A note that depends on a note left waiting on something outside lym is built and released, and its task then waits on that note indefinitely, against the rule that only a note waiting outside lym stays.
    fix: "In role-autonomy.md's Releasing every other note, extend the bullet at line 191: a note whose depends_on names an entry that itself waits on something outside lym, directly or through its own depends_on, is left a note too."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:386
    summary: The orch role still says a code fix runs as a board note the operator releases, while under full the orch now releases such a note itself.
    fix: "In contracts/orchrole/orch-role.md:386, replace \"as a board note the operator releases\" with \"as a board note, released as the run loop and role-autonomy.md say\"."
---

### [BLOCKING] The orch never learns there is a note to release

**Location:** `contracts/orchrole/role-autonomy.md:184`

**Issue:** The new section has the orch read the board on a `[dobby triage]` line, on a landing line and on its first turn under `full`.
Only the prime's dobby posts a triage line, and only while a bug note is unseen or due (`internal/dobbyengine/doc.go:551`, `internal/dobbyengine/triage.go:198-199`), so a beam's orch never gets one.
`beam.land_notice` defaults to off (`internal/dobbyengine/template.yaml:7`), so a landing line comes only for motif runs.
The autonomy toggle writes config and posts nothing (`internal/beamcli/autonomytoggle.go:95-98`), so an orch switched to `full` mid-session has no way to tell its first turn under `full`.
A note filed after that first turn waits for the operator, the failure the board entry was filed for.
`_lym/landing/summary.md`'s Design decisions says "those wakes already reach the orch regularly", which the code contradicts.

### [MEDIUM] Tasks of one pass are not chained

**Location:** `contracts/orchrole/role-autonomy.md:203`

**Issue:** Every group is merged and promoted before "Then release each task", and `depends_on` names only running or released tasks.
Two tasks made in the same pass that share a module label, such as a note labelled `boardengine` and `boardcli` beside one labelled `boardcli`, name neither each other and run in parallel on one package.
The board entry asks for darn bundles chained by `depends_on`.

### [MEDIUM] Projects released alone or never

**Location:** `contracts/orchrole/role-autonomy.md:205`

**Issue:** A kept note in a project stays in that project and is released by a plain `set-status` on the member, which `SetStatusReleasingProject` passes to `SetStatus` without a project gate (`internal/boardengine/projectrelease.go:37-38`).
The draft-task bullet at line 208 holds every draft task in a project for the project's release, "the operator's call".
The two disagree, and the second leaves draft tasks the board entry asks released ("draft tasks alike") with no path to release.

### [MEDIUM] Research notes skip the board policy's run cap

**Location:** `contracts/orchrole/role-autonomy.md:200`

**Issue:** `internal/heddleengine/board-policy.md:66-70` still says a bench, spike or exploration runs when the operator approves it and that its body states an exact cap on runs.
The new section releases every research note as a `research` task with no such check, and the board policy's research bullet keeps no full-autonomy exception, so the two rule documents disagree and an uncapped study can be released.

### [MEDIUM] Notes filed before full are treated two ways

**Location:** `contracts/orchrole/role-autonomy.md:182`

**Issue:** The dobby holds every bug note filed before the prime stood at `full` and never lists it (`internal/dobbyengine/triage.go:82-83`, `:187`), and the new section leaves every bug note to triage.
Every other note from that time is released at the orch's first read.
Whether held bug notes stay the operator's is a choice the board entry ("every note it can build on its own") does not settle and the diff does not state.

### [LOW] A note behind a waiting note is released to wait forever

**Location:** `contracts/orchrole/role-autonomy.md:191`

**Issue:** A note that waits on another board entry is built with that entry in `depends_on`.
When that entry is a note left because it waits on a credential or another machine, the released task waits on it indefinitely.

### [LOW] Orch role still says the operator releases fix notes

**Location:** `contracts/orchrole/orch-role.md:386`

**Issue:** The line says a code fix runs "as a board note the operator releases".
Under `full` the orch now releases such a note itself (`contracts/orchrole/role-autonomy.md:146-147`).

## Rejected

- code-correctness: releasing a draft task whose recipe is `motif` contradicts the motif reservation. Rejected: the opening reserves making a motif task, and the board entry asks for draft tasks to be released alike; releasing one the operator already made is not making one.
- code-scope: leaving a note that needs a Discussion with the operator or splits into several tasks is unlicensed. Rejected: the board entry releases notes the orch can build on its own, as darn bundles; such a note is not one.
- code-scope: a lone bug note that is not due waits indefinitely. Rejected: it comes due after `beam.triage_wait_h` and is then listed (`internal/dobbyengine/triage.go:194`); the held set is kept as F5.
