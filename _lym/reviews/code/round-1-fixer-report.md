---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made the proposed docs and change-description edits, and departed from \"Leave the code as it is\" for comment text only: the same false claim stood in the FiveHourTarget comment in pacing.go and the five_hour_target comment in template.yaml. No behaviour changed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## What changed

Commits `a9e2f9b24` and `95b974ed6` hold the repository changes. The change description lives under `_lym` and is not part of them.
`95b974ed6` repairs a comment-wrap gate finding: the new `FiveHourTarget` comment in `pacing.go` is now two sentences, one per line.

- **F1:** `docs/reference/claude-accounts.md` now says the target bounds the forecast over the horizon only, so a window spent early can reach its limit before its reset, and links to "At a usage limit".
  The opening paragraph of `_lym/landing/summary.md` says the same.
  The comments in `internal/shuttleengine/claudeengine/pacing.go` and `template.yaml` carried the same "without reaching it" claim and are corrected too.
- **F2:** the `window_room` bullet in `_lym/landing/summary.md` now carries the figures 3.25 and 37, checked against `windowRoomScore`, and drops both unsupported claims.
- **F3:** the seven-day bullet in `_lym/landing/summary.md` now says the forecast is shown in the account views and orders nothing.

`lym gate test ./internal/shuttleengine/claudeengine` passed with 0 failed and 10 skipped, both before `a9e2f9b24` and again before `95b974ed6`; the second run started no test binary.
`lym loom validate-description` answered ok.
No test was added or changed, so there was nothing to red-check.

## Self-check

All four forks returned a report. They ran before the comment-wrap repair, and no further forks were spawned.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings, and no finding left unchecked.

## Disputed

## Deferred

## Rulings
