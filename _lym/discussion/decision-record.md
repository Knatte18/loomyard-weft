## Goal

```markdown
Imported from [issue #511](https://github.com/Knatte18/loomyard/issues/511).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `.lym/shed/`, `.lym/`.

## What happened

On a hub whose anchor is a subdirectory of the worktree (`src/csharp/<Solution>`), a newly created task worktree got an untracked `.lym/shed/<slug>/pre-push-rescue-notice` at the worktree **root** instead of under the anchor.
The run's Preflight then blocked on `worktree-clean: uncommitted code changes: ?? .lym/`.
The file was empty. Removing it by hand and resuming let the run continue.

Nothing should ever be written to `<worktree root>/.lym` on such a hub; every lym file belongs under the anchor.

## Likely cause, read from the code

- `shedrun.RescueNoticeFile` builds its path from `ScratchDir(l, runID)`, which joins `l.AnchorPath()`, so the path is correct whenever the location's anchor is.
- The location's anchor comes from `lymcwd.ResolveWithin` → `anchorRelOrRoot` → `readRecordedAnchor`, which reads `<hub>/<name>-weft/.lym-anchor`.
- When that file does not exist, `readRecordedAnchor` returns `found=false` with no error, and `anchorRelOrRoot` silently returns `"."`, the worktree root.
- File times of the new worktree, all at the same second:
  - `.447` the task worktree directory is created
  - `.623` its weft sibling is created
  - `.671` `<name>-weft/.lym-anchor` is written
- A location built for the worktree in those ~0.22 s, such as the pusher's (`newPusherPrePushCheck` → `announcedBefore(shedrun.RescueNoticeFile(...))`), takes the root as its anchor and writes there.
  The stray file had been deleted before its exact second was read, so the race is inferred from the timestamps and the code, not observed.

## Two defects

1. The anchor record is written after the worktree exists and processes can already resolve a location in it.
   It should be written before the worktree is usable, or the pusher and other background processes should not start until it is.
2. A missing anchor record silently falls back to the root.
   On a hub whose recorded anchors are subdirectories, a missing record should be an error, not the root.

## Suggested checks

- A test that creates a pair on a hub with a subdirectory anchor and resolves a location in the worktree before and after the anchor record is written: the first should fail, never return the root.
- A guard in `announcedBefore` and other writers under `.lym/` refusing a path outside the recorded anchor.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - change-description-overclaims (class consistency, severity MEDIUM, open in rounds 1)
  - named-worktree-writers-still-use-root (class scope, severity MEDIUM, open in rounds 1)
  - refusal-way-forward-wrong-for-missing-sibling-or-blank-marker (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
