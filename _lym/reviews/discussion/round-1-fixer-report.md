---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer-report — Discussion decision record

F6 is a `decision`-class finding held by the parent; no ruling on it reached this round.

## Changes

- F1: took the review's path (a), which keeps D4's one-write create and release and fits the record's recommended reading of F6.
  D5 now has the board pass the created slug to `applyDraftRule` as released for the triage strand's create write alone, the guard then refusing a task in a live project.
  D4's create bullet points at that; Constraints states the draft-rule fact and its pin in `TestDraftStatus`;
  the boardengine acceptance row now asserts the created task reads released, not draft.
  If the parent picks F6's choice (2), path (c) replaces this.
- F2: D5's create write requires every removed note to load without `outsider_text` and refuses a created task carrying it; D5's Bound and the refused list say so, and the acceptance criterion gains the refused row.
- F3: D5 allows the `issues` a merge carries, `priority` cleared and a project `order` the merge rewrites, each with its source; the refused list narrows `priority` and `order` to match.
  `replayFields` (`internal/boardengine/replay.go`) holds no `created` field, so no `created` allowance was added; the record says so.
  The acceptance criterion gains the pass row.
- F4: D6's settled bullet judges delivery at the line's level kept in the in-flight state, via `stopclass.Decide(stopclass.ActionOrchWake, ...)`.
  The site the review could not find: the `reportFlush` doc holds a slug-less event in scope when its beam names the worktree, which the record now states for the settle event.
  The dobbyengine acceptance criterion gains the batched-settle row.
- F5: D6's escalate bullet and D1's seen-set sentence put the skipped notes in the seen set when the hand-on posts; the dobbyengine acceptance criterion gains the cleared-skip row.
- F7: D7 adds the sweep rule for a skipped note to the role-autonomy.md bullet and rewords the role-triage.md override; the D7 Review acceptance bullet names the sweep rule.
- F8: D1's Bound names the sweep as a second taker and how each write order settles.
- F9: the Auto-mode assumption cites commit `a90c39829` and `piecerContextCap`.
- `support-log.md`'s Review rounds section records the round.

## Self-check

- fix-claims MEDIUM, D1 Bound claimed D5 refuses the later write in either order: fixed; D1 names both orders.
- fix-claims LOW, `Store.carriedIssues` cited in store.go: fixed; it now cites merge.go.
- fix-consistency MEDIUM, the `released` stamp a release sets was not allowed: fixed; D5 allows it, citing `stampReleases`.
- fix-consistency MEDIUM, D1 Bound agent-first order: duplicate of the fix-claims finding; fixed there.
- fix-consistency LOW, Scope's Out line on the sweep stale against D7: fixed; the Out line excepts D7's skip rule.
- fix-consistency LOW, "an entry outside the listing" did not except the order rewrite: fixed.
- fix-proposal MEDIUM, F8 agent-first order: duplicate of the fix-claims finding; fixed there.
- fix-way-forward MEDIUM, D4's escalate-on-refusal clashed with the `gone` and outsider ways forward: fixed; D4 names the two refusals the agent settles itself, and D5 gives each refusal its way forward.
- fix-way-forward LOW, D4 never cleared priority: fixed; D4's upsert sets priority `normal`.
- fix-way-forward LOW, the acceptance row could keep the order-named note: fixed; the row removes it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
