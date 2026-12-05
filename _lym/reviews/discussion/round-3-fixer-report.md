---
dispositions:
  - id: F15
    disposition: fixed-differently
    reason: "Every part of the proposed fix was carried out except one. In the boardengine acceptance refused list, the proposed item 'a release of a task the write made (a status other than draft)' became 'a create write that leaves its task a status other than draft'. A create write cannot release the task it makes: the board drafts an empty status (internal/boardengine/draft.go:34-45), and stampReleases counts as a release only a task left queued (internal/boardengine/queue.go:95-100). So the refused case is a named non-draft status, which is what D5's rule says. Two places the proposed fix did not list also still had the release, and both were changed: D4's escalation text ('beyond the release test', and the third self-settled refusal for a release in a live project), and D1 Bound's 'passes over a released one'."
---

# Round 3 fixer report — discussion

## Changes

F15, in `_lym/discussion/decision-record.md`:

- **Goal:** the agent bundles notes into draft darn tasks and releases none, or sets `triage_skip`.
- **D3:** the `triage-agent-darn` row says the agent makes draft darn tasks and releases none.
- **D4, create-write bullet:** it names no status, so the board drafts the task. The null-status and no-status-means-release clauses are gone.
- **D4, release bullets:** the release-test bullet and the release bullet are deleted. Their project clause is folded into the project bullet: a task in a live project, or one a merge moves into one, goes to the orch's Releasing notes pass, which takes every draft task.
- **D4, escalation:** the escalation list no longer says "beyond the release test". The self-settled refusals are now two; the one for a release in a live project is dropped.
- **D5, create write:** status is no longer among the fields that may change. The `stampReleases` item is gone from the merge's own changes. The release clause, the released-slug passing, the status-signal sentences and the live-project refusal are replaced by one rule: the created task's status after the write must be `draft`.
  - The guard judges the board after `applyDraftRule` and `stampReleases`, as `checkIntakeStrand` does (`internal/boardengine/board.go:177-185`).
  - A write that leaves another status is refused, with the way forward to leave the status unset.
  - Unverified fact checked: `ApplyPatch` (`internal/boardengine/task.go:576-633`) overlays a named status as given and does not check it, so a named non-draft status reaches the guard.
- **D5, refused list:** "a release of a task the write did not create" became "a release of any task". It already held a `depends_on` set.
- **D5, Bound:** each task is draft and has no `depends_on`. The prompt-rule sentence and the release clauses are gone.
- **D8:** the glossary line says draft darn tasks, with no release.
- **Constraints:** the bullet keeps only the draft rule, pinned by the `TestDraftStatus` row at `internal/boardengine/draft_test.go:62`. The one-write create-and-release sentence and the raddle-seeded row are gone.
- **Acceptance, boardengine:** the merge row passes and reads draft. The live-project row is a single-note upsert that passes and reads draft. In the refused list, the no-status live-project create write is replaced with a create write that leaves its task a status other than `draft`.
- **Acceptance, stencil:** it states that every task the agent makes stays draft. The one-write release, the named status and the release test are gone.
- **D1, Bound (from the self-check):** "and passes over a released one" is dropped.

A search of the whole record for "release" and "waits on nothing" now finds only the orch's releases and the added entries, which stay as they are.

## Self-check

- fix-consistency, LOW: D1 Bound's "passes over a released one" still described an agent release. Fixed as proposed.
- fix-consistency, LOW; fix-claims, LOW; fix-proposal, LOW (one finding, merged): the acceptance refused-list item "a release of a task the write made (a status other than `draft`)" named as a release a case that is not one, and split D5's rule apart. Fixed differently: the item now reads "a create write that leaves its task a status other than `draft`", which matches D5's draft-status rule. "A release of a task the write did not create" stays, as the counterpart of D5's "a release of any task".
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
