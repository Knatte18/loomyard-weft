---
dispositions:
  - id: F3
    disposition: fixed-differently
    reason: "D6's replacement sentences went in as proposed, and their facts check out: go1.26.8 testing.go:1780 adds the pre-Parallel time to t.duration, and internal/hubforge/template.go:156-191 builds inside the first caller. The proposed D1 remedy, 'a flow above 6 s alone for its template build shrinks its registration instead of splitting', was not kept. Under D4 a flow's registration holds every run its steps land and the flow adds no run while it runs, so a registration can shrink only if the flow drops D2/D4-fixed steps or moves them to another flow. Moving them is a split. D1 now says a split flow still above 6 s alone splits instead into flows over registrations of their own, each holding only the runs its own steps land, and D7 counts one start state per split flow."
---

# Round 3 fixer-report — decision record

## Changes

- **F3 (fixed differently)**: in `_lym/discussion/decision-record.md`:
  - **D6.** Replaced the sentence that put pre-Parallel setup and template builds outside both bounds. The new text says a test's `--- PASS` line holds four things:
    - its setup before `t.Parallel`;
    - the build of every template it is the first to copy;
    - the build of the shared bare repositories when it runs the binary's first template build;
    - any wait on another test's build of a template it copies.

    It cites go1.26.8 `func (t *T) Parallel` and `internal/hubforge`'s `templateFor`. It keeps the conclusion that D1's measured package figure, not the two bounds, holds the 12 s.
  - **D1.** After the split sentence, added that a flow's alone figure holds the builds D6 names, so a split over copies of one registration leaves the build on one split flow. A split flow still above 6 s alone splits instead into flows over registrations of their own. This trigger reads only the alone `--- PASS` line.
  - **D1 rationale.** The wall-time floor now counts every parallel test's pre-Parallel setup.
  - **D7.** Added that a flow D1 splits over registrations of its own has one start state per split flow.

  The bare-template, lock-wait, D1-rationale and D7 parts come from the self-check below.

No test was added or changed: the target is a decision record, so there was nothing to red-check.

## Self-check

- fix-consistency, MEDIUM: D1's "shrinks its registration instead of splitting" conflicts with D4 and D7. **Fixed**: D1 now prescribes a split over registrations of the flow's own, and D7 counts their start states.
- fix-consistency, LOW: D1's rationale floor leaves out pre-Parallel setup. **Fixed**: the rationale now counts it.
- fix-claims: no findings.
- fix-proposal, MEDIUM: the shrink remedy contradicts D4. This duplicates the fix-consistency MEDIUM. **Fixed** with it.
- fix-proposal, LOW: the PASS line also holds waits on another test's build (`slot.mu`, template.go:160-176) and the shared bare build (hub.go:101-104, `bareTemplateOnce.Do`). **Fixed** in D6. D1 now refers to D6's list.
- fix-way-forward, MEDIUM: "shrinks its registration" can lead nowhere. This duplicates the fix-consistency MEDIUM. **Fixed** with it.
- fix-way-forward, MEDIUM: a task cannot tell a build-driven figure from a step-driven one. **Fixed**: the trigger is now a split flow still above 6 s alone, which the alone `--- PASS` line shows. A flow over its own smaller registration cuts both its build and its steps, so the rule needs no build-only measurement.

Every fork returned a report. None created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Rulings

None.
