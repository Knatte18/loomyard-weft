## Goal

```markdown
## Seen (2026-12-01)

`internal/reedengine`'s tests drive a hand-written `fakeTmux` that types tmux's answers by hand, across many test files.
`creel-daemon-idle-cpu` (`b3823ba6e`) added more cases on it in `serverpanes_test.go`.
`pattern/PATTERN-test-stand-ins.md` says a test drives the real module and that no change adds such a stand-in.

## Idea

Move the cases that check tmux's answers onto the real tmux in the tmux tier, and keep `fakeTmux` only where the real one cannot be driven into the case, or remove it.

## Time cap (operator, 2026-12-02)

The moved cases share tmux servers and sessions where they can, so the tmux tier's run of `internal/reedengine` grows by no more than 30 seconds.
The change description states the package's tmux-tier time before and after.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-02): Two tmux-tier measurement calls for the time cap

Decision: Run lym gate test --tier 2 ./internal/reedengine twice, one call at a time in the foreground: once now on the unchanged base, once after the last commit. At most one repeat of each, only when a run fails for a reason outside the change. The change description states both times and the machine load caveat.

Rationale: The entry's time cap needs a before and after figure, and recorded tier2 runs of the package vary 20-120s with load, so one call each, repeated only on an unrelated failure, bounds the cost.

### Added after Discussion (parent, 2026-12-02): Run the moved tmux-tier tests before the after-measurement

Decision: Before the approved after-measurement, run the 49 moved tests with lym gate test --tier 2 ./internal/reedengine -- -run '^(<the 49 names>)$', one call in the foreground, and after fixes the same call once more at most: 2 calls. Then run the approved after-measurement of the whole package. A failure in the after-measurement caused by the change is fixed and measured again once.

Rationale: The darn-write gate runs tiers 0 and 1 only, so no gate before landing runs the moved tmux-tier tests; a filtered run checks them cheaply before the measured run.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - episode-set-path-has-no-regression-test (class design, severity MEDIUM, open in rounds 1)
  - server-kill-row-lists-before-server-gone (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
