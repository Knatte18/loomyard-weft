## Goal

```markdown
## What was seen

An orch reads `role.md` (about 44 KB) whole at every start and every context cycle,
and `role-autonomy.md` (about 25 KB) beside it whenever its autonomy is `halts` or `full`:
about 17k tokens before it does any work.
`RenderRoleFile` (`internal/orchengine/prompt.go`) renders both from the bytes built into the binary, the same for every orch in every hub,
so an orch reads sections for features its hub has switched off.
On the loomyard hub `loom.code.review_ask_parent`, `motif.discussion.review_ask_parent` and `drift.judge_ask_parent` are false
and `loom.notify_parent_on` is empty, yet the role carries about 80 lines on answering those requests;
another hub, such as the one for NORCE Models, has drift on and needs them.

## The change

Render the role and its autonomy file per worktree from the resolved config, so each orch reads only what is active where it runs.

- **Sections tied to a request mail** move to on-demand files the role points to by the mail that needs them,
  as `role-beams.md` and `role-landing-halts.md` are now:
  the decision-record review, the Code-Review round review, the drift judge's rulings and the `[row reached]` brief.
  A task's `run_settings` can turn each of these on for one run, so the mail, not the worktree's config, is what calls the file in.
  The role keeps one pointer line per file, and renders it only when the key is on in the worktree's resolved config or may be set per task.
- **The settlement table** renders only the column of the worktree's own `beam.autonomy` level,
  and drops the rows whose cell at that level is `lym` or `none`, since the orch takes no step on them.
  The full table stays in an on-demand file for a notice whose `autonomy:` value differs from the worktree's own.
- **Chases** keep only what the orch does when a chase reaches it;
  how lym covers, counts and posts a stall is lym's mechanics and leaves the role.
- **Releasing notes** in `role-autonomy.md` keeps only what the `board-policy` skill does not already say, and points to it for the rest.
- **Duplicates** go:
  the other-hub and other-machine stamps the system prompt already carries;
  the triage settings at the top of `role.md`, which belong in `role-triage.md`;
  passing a wish to a parent orch, which belongs in `role-beams.md`.
- **Escalations from a child** are tightened: the record-then-resume steps every cause repeats are stated once.

The role renders again at each orch launch and context cycle, so a config change reaches the orch's next read.
A hub with every feature on renders the whole role as today.

## Bounds

Nothing an orch must do is lost: every rule either stays in the role, moves to an on-demand file the role points to, or is a duplicate of a text the orch already reads.
The aim is about half the bytes an orch on a hub like loomyard reads at start.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - byte-aim-unmet (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
