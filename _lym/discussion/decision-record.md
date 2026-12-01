## Goal

```markdown
Closes the rule gaps in the code-review fixer's and reviewer's stencils that let a deliberate break land, leave litter,
let a rule pass unenforced, raise findings no one can satisfy, and free a checkout a later round needs.

## Fixer red-check rule lets a batched commit carry the deliberate code break

### Seen

The red-check rule in `contracts/stencils/burler/burler-step-fix.md` says to break the code, run the test, restore the code before the change is committed and check with `git diff` that only intended changes remain.
It does not say that the restore and its check must finish, with their results read, before the commit call is sent.
It names no restore method either.
Two faults follow (issues #334, #335, #346):

- Calls sent in one message do not stop when an earlier one fails.
  Twice a fixer sent its restoring edits and its `git commit` together;
  a restoring edit did not match (once a trailing space the breaking edit had lost), and the commit ran with the deliberate break in it.
  A follow-up commit repaired it, and only the agent noticing the failed edit led to that.
  (tasks `arbiter-render-first`, `dobby-parked-runs`, notes `burler-code-r1.md`)
- A fixer that needed a restore point made it with a temporary commit.
  lym pushed the commit within the session, so it could not be reworded.
  The pushed branch holds "WIP red-check base" commits, with the real change under them.
  (task `farm-tier-run`, note `burler-code-r2.md`)

### Idea

- In the red-check rule, require the restore and the diff check to finish, and their results to be read, before the commit is sent in a later message.
- Name a restore method that is never pushed: restore each break with Edit, or commit the real change under its final message before breaking anything.
- Check the other stencils that ask for a hand-made break for the same gap.
- Consider a mechanical alternative: a red-check verb that applies the break, runs the one test and restores the tree itself,
  or a guard comparing the committed tree against the tree the passing gate ran on.

## Self-check fork's throwaway repository: location is ambiguous and the fork cannot remove it

Imported from [issue #352](https://github.com/Knatte18/loomyard/issues/352).

**What happened.**
A self-check fork of a code-review fixer made a throwaway repository under `.scratch`.
It was then denied removing it, and the directory `.scratch/follow.<suffix>`, holding a `.git`, was left behind.

The fork boilerplate (`contracts/stencils/burler/burler-fix-self-check.md`) says:

> never write, edit or delete a file outside a throwaway repository you created as below
>
> you may change state only in a throwaway repository you create outside the target

**Why it is abnormal.**
- "Outside the target" names no location. `.scratch` lies inside the worktree by path, so a fork can take it as an allowed place or a forbidden one.
- The engine edit directive tells agents to put scratch files under `.scratch/`, and also says never to create a git worktree, clone or checkout there. It does not mention `git init`.
- The fork could create the repository but not remove it, so it leaves litter.

**What to do.**
Name the directory where a fork may create a throwaway repository, consistently with the edit directive.
Let the fork, or the fixer after it, remove what the fork created there.

Provenance: task `record-history-check-cpu`, note `burler-code-r1.md`.

## Fixer's never-git-on-_lym rule is not enforced and leaves no way to size the records branch

Imported from [issue #351](https://github.com/Knatte18/loomyard/issues/351).

**What happened.**
A code-review fixer ran a read-only `git -C _lym rev-list --count` to size the records branch, and the command ran.
The agent itself reported this as a rule slip.
The fix step's rule (`contracts/stencils/burler/burler-step-fix.md`) says:

> You must never push,
> and you must never run any git command against a `_lym` path

**Why it is abnormal.**
The rule is stated in prompt text, and nothing refused the command.
The note names a need, sizing the records branch, and no sanctioned way to meet it.

**What to do.**
Decide whether read-only git on `_lym` is allowed for a fixer.
If it is, say so in the rule.
If it is not, have the shell guard refuse it, and offer a `lym` verb that reports what a fixer may need to know about the records branch.

Provenance: task `record-history-check-cpu`, note `burler-code-r1.md`.

## Code-review fixer cannot take a measurement a finding asks for at the merge base

Imported from [issue #350](https://github.com/Knatte18/loomyard/issues/350).

**What happened.**
In a code-review round, a finding asked the fixer for a measurement taken at the merge base.
A fixer may make no second checkout, so it could not build the merge-base binary.
The figure was taken only because the installed `lym` happened to match the merge base in the sources of the measured verb.

**Why it is abnormal.**
A review can raise a finding that the fixer has no sanctioned way to satisfy.
Whether it can be answered then depends on which `lym` build is installed on the machine.

**What to do.**
Either give the round a sanctioned way to obtain a merge-base build or baseline figure,
or tell reviewers not to raise findings that need one, and tell the fixer how to record such a finding.

Provenance: task `record-history-check-cpu`, note `burler-code-r1.md`.

## A before checkout is released before code review, so a measurement that review fixes make stale cannot be redone

Imported from [issue #359](https://github.com/Knatte18/loomyard/issues/359).

### What happened

A run had a before/after measurement as one of its plan cards.
The card needed a second checkout of an older commit, which the implementer asked its parent for, since it creates no worktree of its own.
When the card was done, the implementer reported that it was finished with the checkout and that it could be removed.
The checkout was then removed.

Code review ran afterwards.
Its fixes changed code and tests, so the measured "final tree" was no longer final, and a review finding asked for the measurement to be redone after every other fix.
The checkout still existed when the fix round started and was gone when the measurement came due.
The fixer could apply only a fallback: say in the report which later commits its figures leave out.
The re-measurement was deferred.

### Why it is abnormal

A measurement of the final tree is placed before the step that still changes the tree, so any review fix to the measured code makes it stale.
The resource the redo needs is released when the card ends, not when the review loop ends, and nothing records that a later round may need it.

### What to do

- Keep a parent-supplied before checkout until the part's review loop ends: have the implementer and orch stencils say so, or have lym track such a resource and release it at that point.
- Consider letting a plan mark a measurement as due after review, so that it measures the tree that lands.

Provenance: task `fabric-core-records-guards`, note `burler-code-r1.md`.

## Review prompt: read a state's writer before a finding narrows when a hook acts on it

Imported from [issue #327](https://github.com/Knatte18/loomyard/issues/327).

**What happened.** In a Code-Review round (round 1), a review finding read a hook as keyed on one field of a state record.
Its proposed fix narrowed when the hook acts, and its proposed test row built a record to match.
The record's producer never writes that combination of fields, so the proposal made a reachable behaviour unreachable.
The fixer applied the proposal as written, and only the fix-proposal self-check fork caught it.

**Why it is abnormal.** A review proposal that rests on a state no writer produces passes its own proposed test while removing real behaviour.
One late check stood between it and the branch.

**What to do.** Have the review prompt require the reviewer to read the writer of a state before proposing a finding that narrows when a hook acts on that state.
A proposed test row should build only states a writer produces.

Provenance: task `parked-run-state`, note `burler-code-r1.md`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-01): No test seam: the fix is stencil instruction text

Decision: The red-first check does not apply: every gap the entry names is closed by instruction text in stencils and the orch role, with no code path changed, so no test can fail on the merge base and pass after.

Rationale: Only agent behaviour under the new prompt text changes; a test pinning stencil wording would pin human-read text.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - self-check-removal-contradicts-write-surface (class consistency, severity MEDIUM, open in rounds 1)
  - summary-says-rm-rf (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
