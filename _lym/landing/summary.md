# Load board-policy in every role that picks a recipe or profile

The triage, board-tidy and raddle roles now load the `board-policy` skill, and the writer and card templates now say where a wait goes.

## What changes

- Before, only the orch and the board session opened by the prime's `board` button loaded `board-policy`.
  The triage agent bundles notes and makes motif tasks, yet loaded `scribe:prose` and `ly:board`.
  board-tidy loaded `ly:board` alone.
  raddle picks each part's recipe and profile and loaded neither board skill.
- `internal/agentconfig/template.yaml` now adds `board-policy` to the skill lists of `triage`, `board-tidy` and `raddle`.
- `contracts/orchrole/role-triage.md` named the policy by its retired name `ly:board-policy` in two lines.
  Both now read `board-policy`.
- The darn writer (`darn-template-write.md`) and the plan's card (`loom-template-plan.md`) file follow-up notes
  but said nothing of `depends_on`, so a note waiting on its own task could name the wait only in its body.
  Each template now states that a wait on another entry, this task included, goes in `depends_on`, set with `lym board set-deps`, never in the body.
- `docs/overview.md` no longer lists only the orch and the board agent as following the `board-policy` skill.
  Its line now reads "every role that works on the board's entries, the orch among them".
  That wording is broader than the skill lists: the writer and the card work on entries and do not load the skill,
  so the line may want narrowing to the roles that pick a recipe, profile or bundle.

## Design decisions

- The writer and the card get the `depends_on` rule as a line in their templates, not the `board-policy` skill,
  because only the roles that pick an entry's recipe, profile or bundle load the skill.
- `internal/shuttleparity/seats_test.go`: the parity fixture's `addSkills` took only skills written `<plugin>:<name>` and failed on any other.
  `board-policy` is a project skill with no plugin, so it now writes a bare name as a project skill under `agentconfig.ProjectSkillsDir`, which both engines find.
  A name with an empty plugin or skill part still fails the fixture.

## Closes

No issue.

## To check by hand

- Start a triage, board-tidy and raddle session and confirm each loads `board-policy` in its first turn.
  The parity fixture covers the engines' skill discovery, not a live session.

## Merge danger

**Door:** two-way
**Blast radius:** roles
