---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/goal-driven-research.md:7
    summary: "The diff builds the study's gap 9, but the study's preamble and its index entry still say nothing has acted on it, which breaks PATTERN-research-preamble."
    fix: "In docs/research/goal-driven-research.md set the preamble's `status` to `acted-on` and replace its `outcome` text with: a run agent's note that names no project now goes into the project of the run's entry, and the sampler's prompt follows that rule (`run-note-default-project`); the study's other gaps stand as written. In docs/research/README.md:57 replace the text after `Outcome:` with the same outcome, or a shorter one. Neither outcome may open with `open`, `declined` or `superseded`, since cmd/lym/researchpreamble_test.go refuses that for an acted-on study. Leave the rest of the report as it is."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: contracts/stencils/loom/loom-fragment-run-limits.md:24
    summary: "The rule agents read says without exception that a note with no project goes into the run's project or beam, but the board leaves it in the root when there is no such project or it takes no new member."
    fix: "In contracts/stencils/loom/loom-fragment-run-limits.md, add one line after the line that opens `A note written with no `project` goes into`: `It stays in the root when there is no such project, or when that project is done or held by a run.` Make no change to openProjectOfRun: checkProjectField in internal/boardengine/project.go refuses a new member of a done or held project, so placing the note there would refuse the whole write."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/cli.go:718
    summary: "The help of upsert-batch and merge lists what their notice names and leaves out the project the board now chooses for a run agent's note."
    fix: "In internal/boardcli/cli.go, in the `Long` text of upsertBatchCmd (line 718) and of mergeCmd (line 1063), change the opening of the notice sentence from `The \"notice\" names siblings sharing` to `The \"notice\" names the project chosen for a run agent's new note, and siblings sharing`. Keep each `Long` within the 2000 bytes maxLongBytes in cmd/lym/clitree_test.go allows; merge's exact `Long` size is unverified, so shorten its own notice sentence if the cap test fails. Leave upsert's help as it is: the change description says it is at the cap, and the package doc states the rule."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/config.go:71
    summary: "The doc of Config.HubShortname names filed_by as the only thing the shortname decides, but it now also decides whether a run agent's note gets the run's project."
    fix: "In internal/boardengine/config.go replace the comment line `// A note a run agent adds carries filed_by only when StrandName carries this shortname.` with `// A note a run agent adds carries filed_by, and takes its run's project by default, only when StrandName carries this shortname.`"
---

The code does what the board entry asks.
The placement runs inside the locked write, before the project rules, the render check and the save, so a placed note passes the same checks as one that names its project.
`lym gate test ./internal/boardengine ./internal/boardcli` passed on this tree: 1569 passed, 0 failed, 8 skipped in `tier0`, the one tier it ran.

### [BLOCKING] The study this change acts on still reads as open

**Location:** docs/research/goal-driven-research.md:7, and docs/research/README.md:57

**Issue:** Section 9 of the study recommends to "set the project in code when a run's agent files a note without one, beside `stampFiledBy`", which is what the diff builds.
Its "Bugs found on the way" also names the sampler prompt the diff changes.
The preamble still holds `status: open` and "nothing has yet acted on the study", and so does the index entry.
`PATTERN-research-preamble` requires a change that acts on a study to update both in the same change.
The test cannot see a stale status, so only review catches this.
The severity follows the directive: a violation of a listed constraint is BLOCKING.

### [LOW] The agents' rule leaves out when the note stays in the root

**Location:** contracts/stencils/loom/loom-fragment-run-limits.md:24

**Issue:** The fragment states the default with no exception.
`openProjectOfRun` returns no project when the run's entry has none, or when that project is done, off the board or held by a run.
The write then carries no notice, so an agent that trusts the fragment believes the note went into the project.
The held case includes a beam whose own run stands at Finalize.
The lens rated this MEDIUM as a design defect; it is LOW, because the code follows the existing membership rule,
the board entry itself lists most of these exceptions, and no landing stencil tells its agent to file a note.

### [LOW] Two help texts leave the chosen project out of the notice

**Location:** internal/boardcli/cli.go:718, and internal/boardcli/cli.go:1063

**Issue:** Both texts say what the `notice` names and mention only siblings.
The change description explains the omission for `upsert` alone, whose help is at its length cap.
The printed help of `upsert-batch` is 1078 bytes in all, so the cap does not hold there.

### [LOW] The `HubShortname` doc names only half of what it decides

**Location:** internal/boardengine/config.go:71

**Issue:** `placeRunNotes` reads the shortname through `hubRunSlug`, as `stampFiledBy` does.
A caller that leaves the field empty now also turns off the default project, and the doc does not say so.

## Focus questions settled

- **Placement after the write's `fn`:** not a defect.
  `writeReporting` places the note before the critical section runs `checkProjectRules`, `checkRenders` and the save.
  The returned task is read again by slug, the event compares the final entries, and the replay merges `project` as a field.
- **Write paths:** `upsert`, `upsert-batch` and `merge` are covered.
  The arbiter's follow-up is filed by `boardNoteFiler` with no strand name, and it sets the task's project itself.
- **Slug keys:** not a defect.
  A new entry stores the payload's slug unchanged, a missing slug is refused earlier, and `null` counts as an empty project.
- **Held project:** it follows from `checkProjectField`, which refuses a new member of a held project.
  A beam's own run gives its notes the beam at every row up to and including `Beam-Await`; from `Finalize` on the beam is held.
- **One statement of the rule:** the fragment holds it, and the sampler text points there.
  `loom-run-calls-spec.md` says "in the task's project", which agrees. F2 covers the missing exception.
- **Notice command:** it is valid shell and JSON, and it moves the note, since a run agent may edit an existing note's project.
- **Tests:** each reshaped row still checks what its name says.
  No row covers a held project, a project that is gone, or a merge that carries a removed entry's project.
  None of these is a critical case under the test-economy rule, so no test is asked for.

## Rejected

- Placing the note in a beam held at Finalize, or adding a notice for a note left in the root (lens code-correctness): the membership rule refuses the placement, and the entry asks the answer to name a project the board chose, not one it did not. The text gap is kept as F2.
- `boardNoteFiler` uses only `task.Project`, so a run on a beam's own entry would file in the root (lens code-affected-set, outside its lens): the code predates the diff, it writes with no agent's session name, and the pawl recipe has no review round of its own whose ruling could leave a follow-up.
- `contracts/specs/loom-run-calls-spec.md` is unchanged though the entry's `touches` lists it: its wording agrees with the rule, and the entry asks for one statement.
- Commit `5374c14f8` says the extra seed entries raised the test CPU time and gives no figure: it states the cause of a restructuring, not agreement with a reference or a measured improvement.
