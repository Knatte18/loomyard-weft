## Goal

```markdown
## Seen (2026-12-03, hand check 1 of the KDE placement)

With `desktop.window_placement: next` on the machine layer and `beam.window_placement` unset on the prime,
the orch ran `lym reed window /home/knatte/Code/loomyard-LYMHUB/broad-tests-gatecli` at 14:59 while the operator stood on desktop B2.
The worktree's home in `_bolt/.lym/window-places/places.json` is B3, where its first window already sat.
The new window opened on B2, the active desktop, and stayed there; places.json then recorded `lastDesktop` B2 with home B3.

The KWin journal (`journalctl --user -u plasma-kwin_wayland.service`) shows three `lym-kwinplace` query runs at 14:59:15 to 14:59:17,
each ending with `end {}`, and no arm script and no move.
The machine's `desktop.window_command` (`arrange-to-tiles.sh`) ran right after, as it does only for a window the placement did not move.
In the last query, B3's tile report lists its four lower tiles with no windows,
though T4, T6 and T12 have frame geometry inside them; so B3 read as having free tiles.

## Idea

Find why the placement neither armed the window for B3 before launch nor moved it after it showed,
and log the plan with its anchor and reason where the operator can read it, as the package doc says each plan is logged.
A second window of a worktree that already has one open is a case the fix covers: it should go to the home desktop too.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Window placement read above the task worktree

Decision: Option A: for a task, note or project entry, beam.window_placement is read from its board entry's run_settings and the places above it, never from its worktree's own beam.yaml, as the account keys already are. Existing worktrees are repaired too. lym config beam --set window_placement in a task worktree stops counting, and its way-forward text names run_settings.

Rationale: A worktree's forked beam.yaml froze the prime's old value, so a setting changed on the prime never reached a running task's windows; reading from above fixes existing worktrees as well, and matches how the account keys resolve.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - set-verb-writes-window-placement-in-task-worktree (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
