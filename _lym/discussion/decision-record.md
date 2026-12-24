## Goal

```markdown
## What was seen

On 2026-12-24 Septim, a Windows machine with a farm user, moved from the old pairing to `lym peer join`.

- `lym peer join --farm-for all` got its yes, wrote the two setup scripts and gave the machine no role.
  It then asked for the same join again after the scripts (`internal/peercli/join.go`, "this machine has no role yet").
- Until the second join, the window `lym farm - keep open` said that the farm is not running, without naming the join as the missing step.
- `.wslconfig` held `memory=32GB`, which the operator had chosen.
  `lym-farm-setup.cmd` raises such a value to the host's memory less 8 GB, 53 GB here, and restarts WSL.

## Workaround used

- The operator ran the same join a second time.
- `.wslconfig` now holds `memory=34359738368`, the same 32 GB in bytes. The script cannot read that value and leaves it.

## Expected

The operator approves a machine once, and everything after that happens by itself, as in a peer to peer network:

- One join records the approved role at once.
  The role takes effect, and the peer service starts, when the setup scripts have run; no second join is asked for.
- The farm window names the step that is missing.
- The setup script keeps a memory value the operator set, and says what the farm would like instead.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - awaiting-join-unlinked-name-records-nothing (class decision, severity MEDIUM, open in rounds 1)
  - pattern-ask-before-question-lacks-awaiting-exception (class consistency, severity MEDIUM, open in rounds 1)
  - windows-script-section-still-describes-memory-raise (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-9bc47b -->
- Ruled by arbiter on 2026-12-24, on finding F2, at round 1 at Code-Bouncer of run peer-join-once: Accept the gap and keep the code: on a WSL machine that awaits its Windows script, a join whose --farm-for or --trust-orch names a machine not linked yet records nothing, asks for no yes and names the same join as the step after the script, since PATTERN-peer-join forbids recording a bare name for a later exchange to fill; no Pattern-Departure trailer is needed, as this ruling explains the difference from the goal.
<!-- /lym:ruling arbiter-r1-9bc47b -->
