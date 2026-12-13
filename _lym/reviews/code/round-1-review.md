---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/orchrole/role-triage.md:16
    summary: Below full the orch proposes only bundles, and the diff's new split makes a lone note no bundle, so a lone note gets no proposal
    fix: "In contracts/orchrole/role-triage.md, line 16, replace \"otherwise you propose the bundles to the operator\" with \"otherwise you propose the tasks to the operator\"; line 56, rename the heading to \"## When you propose the tasks\"; line 59, replace \"Propose each bundle to the operator: the notes in it, the task they become and its profile.\" with \"Propose each group to the operator, a lone note included: the notes in it, the task they become and its profile.\" In internal/dobbyengine/triage.go:491, change the ask to \"notes to propose to the operator as darn tasks, one per package group, releasing none until they approve: \". In README.md:79, change \"Below `full` the orch proposes bundles of them to you;\" to \"Below `full` the orch proposes tasks from them to you;\". A grep finds no test or other file asserting the old heading or the old ask text."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: contracts/stencils/beam/beam-template-triage-agent.md:33
    summary: A lone covered note carrying depends_on is now written on every line that lists it, refused by the guard and escalated to the orch each time, where before it escalated once when due
    fix: "In contracts/stencils/beam/beam-template-triage-agent.md, after step 1's leave-out list (lines 33-34), add the line \"   Leave out of every group a note that carries `depends_on`, and report it `waits`.\" At line 65, change \"A refusal because a note is parked or carries `depends_on` is one to escalate, whatever way forward it names.\" to \"A refusal because a note is parked is one to escalate, whatever way forward it names.\" Rests on: postTriage re-lists every covered note outside the held set on each line (internal/dobbyengine/triage.go:414-427), covered() ignores depends_on (triage.go:84-96), and judgeTriageCreate refuses a note with depends_on (internal/boardengine/triageguard.go:203-204)."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2372
    summary: overview, README and template.yaml say every group a line lists becomes a task on that line, which is false below full, where the line asks for proposals, and for the notes that stay notes
    fix: "In docs/overview.md:2372, replace the sentence with \"It never holds back a note a line lists: at `full` each package group on a line, a lone note too, becomes one task on that line, and below `full` one proposal, bar the notes that stay notes.\" In README.md:81, replace with \"At `full` each group of notes on one package becomes one task as soon as a line lists it, a lone note included, and below `full` one proposal.\" In internal/dobbyengine/template.yaml:29, replace \"a note a line lists becomes a task on that line, alone or bundled, without waiting for this\" with \"a note a line lists is made a task, or proposed below full, on that line, alone or bundled, without waiting for this\"."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-template-triage-agent.md:41
    summary: The re-read after the merges and before the promote, the kept note's project and the why naming the notes bundled are worded for a merge only, and a group of one now passes through them with no merge
    fix: "In contracts/stencils/beam/beam-template-triage-agent.md, step 4 (lines 41-42): \"4. For a bundle, after the merges and before the promote, read the kept entry again.\" keeping its second line; step 6 (line 45): \"Keep the task in its note's project, for a bundle the kept note's or a merged note's project,\". In contracts/orchrole/role-triage.md, line 42: \"- For a bundle, after the merges and before the promote, read the kept entry again.\"; line 47: \"- It stays in the project of its note, for a bundle the kept note's,\" keeping the rest; line 49: replace \"naming the notes bundled\" with \"naming the task's notes\"."
---

### [MEDIUM] A lone note gets no proposal below full

**Location:** `contracts/orchrole/role-triage.md:16`, `:56`, `:59`; `internal/dobbyengine/triage.go:491`; `README.md:79`

**Issue:** The new grouping rule (`role-triage.md:26-27`) splits a group of one, "a task of its own", from a group of two or more, "one bundle".
Below `full`, line 16 has the orch "propose the bundles", and the proposal section proposes "each bundle".
Read by the diff's own split, a lone note is no bundle, so the orch has no instruction to propose it, and the dobby's line text below `full` asks for "darn-task bundles" too.
Before the diff a lone due note "becomes one bundle", so bundles covered it.

### [MEDIUM] A lone note with depends_on escalates on every line

**Location:** `contracts/stencils/beam/beam-template-triage-agent.md:33-34`, `:65`

**Issue:** Each line lists every covered note outside the held set (`triage.go:414-427`), and `covered()` does not drop a note carrying `depends_on`.
Step 3 now has the agent make a lone note a task on every line that lists it; the guard refuses it (`triageguard.go:203-204`), and the stencil says that refusal is one to escalate.
Before the diff a lone note waited without a write until its one due line, so it escalated once; now it wakes the orch on every line at `full` until the dependency clears.

### [MEDIUM] Docs claim every listed group becomes a task at every level

**Location:** `docs/overview.md:2372`, `README.md:81`, `internal/dobbyengine/template.yaml:29`

**Issue:** Each new sentence states, with no level named, that a group a line lists becomes a task on that line.
Below `full`, the `darn-from-triage` row reads `operator` and `triageLine` asks only for proposals (`triage.go:491-494`).
At every level the notes that stay notes (project or `wide` work, a `feature` note kept for the operator) never become tasks on the line.
`README.md:81` follows the sentence saying the orch proposes below `full`, so the two contradict each other.

### [LOW] Merge-only steps read for a group of one

**Location:** `contracts/stencils/beam/beam-template-triage-agent.md:41-42`, `:45`; `contracts/orchrole/role-triage.md:42-43`, `:47`, `:49`

**Issue:** The re-read "after the merges and before the promote", the "kept note's project" and the `why` "naming the notes bundled" assume a merge.
A lone note now passes through each step with no merge and no kept note; the first read's `outsider_text` skip still catches the case the re-read guards, so the effect is unclear wording, not a wrong outcome.

## Rejected

- code-scope's finding that `beam.triage_wait_h` keeps a due-line role beside its sweep role, against the Idea's "keeps only its sweep role": the Idea defines that role as bringing back a note no line took or one whose skip was cleared, and the due line now does only that, below `full` where no sweep runs; the due mark no longer decides grouping.

## Focus verdicts

- Focus 1: the role text, agent stencil, `triageAgentWrites` and `doc.go` give a lone note a task with profile `light`. The autonomy mail stencil `autonomy-kind-triage.md` already reads "bundle each group into one draft darn task", which holds for a group of one; its missing profile and its `upsert` for a bundle predate the diff and are not raised. The proposal wording is F1.
- Focus 2: F4, and the `outsider_text` refusal wording "leave it out of the bundle" at stencil line 63 reads acceptably for a group of one.
- Focus 3: the worded lone-note `lym board upsert` passes `judgeTriageCreate`, since `normal` priority is stored empty (`internal/boardengine/task.go:374`) and the project is unchanged. A parked note is never listed, since `covered()` drops it. A note with `depends_on` is F2.
- Focus 4: the `config.go`, `doc.go` and the `beam.triage_wait_h` sentences match `postTriage` and `sweepCandidates`; the overbroad sentences are F3.
