## Goal

```markdown
## What was seen (2026-12-07)

Typing into a Claude Code session through `lym reed attach` lags visibly on Neve and on OSL-1046.
Both machines now run Ubuntu 26 with Plasma 6 on Wayland, Konsole 25.12 and tmux 3.6a.
The lag was not there on OSL-1046 before its move from Ubuntu 24.04 (tmux 3.4) to Ubuntu 26.
The operator tested on Neve: typing in bash in a plain Konsole does not lag,
and neither does a Claude Code session started straight in Konsole with no tmux.
Nor does Claude Code in a plain tmux 3.6 server with no config, started from Konsole (`tmux -L lagtest new claude`).
So the lag comes from the server, options, status line or hooks reed gives tmux, not from tmux 3.6 itself.
Yet reed did not lag under tmux 3.4 on Ubuntu 24.04 and Plasma 5,
so some part of reed's setup behaves differently under tmux 3.6, or under Konsole 25.12 on Wayland.
Read the tmux 3.5 and 3.6 change logs for changed defaults and behaviour of the options, hooks and formats reed sets.
Case (1) below is the baseline, known to be fine by feel.

Candidates seen in the code, unproven:

- The status line's `#()` jobs (sync field, Slack state, autonomy level) at `status-interval` 5, each starting `lym`.
- reed's other pinned options and hooks (`mouse`, the window-resized and unseen-clear hooks).
- A tmux 3.6 change in how it passes Claude Code's redraws through, such as synchronized output.

## Idea

A research task measures the time from a key sent to its echo drawn by an outer terminal,
for one pane running a program that echoes each key and redraws a screen the way Claude Code does:
(1) plain tmux 3.6 with no config, (2) tmux 3.6 under a reed server with every option, hook and status job reed sets,
(3) like (2) with the status `#()` jobs removed, (4) like (2) with mouse off.
Each case 3 repeats of 200 keys, at the machine's load at the time, with the 1-minute load recorded per call.
The report names the case and the option that adds the lag, and the fix to make.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-07): Report only, no bug fixed

Decision: This run measures and reports; it makes no fix. The report names the case, the option that adds the lag and the fix to make. No bug fixed, so no red-first test.

Rationale: The entry's Idea ends with the report naming the fix to make; a research profile run writes a report. The fix is a later task once the cause is known.

### Added after Discussion (parent, 2026-12-07): No bug fixed: this run reports the typing lag and fixes nothing

Decision: The run commits a study test and a report only; no fix lands, so no red-first test is required.

Rationale: The operator asked for an agent to find the cause of the lag; the fix is a later task once the report names it.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - inferred-cause-stated-as-measured (class design, severity MEDIUM, open in rounds 1)
  - read-counters-reported-as-pane-output (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
