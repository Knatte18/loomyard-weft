## Goal

```markdown
## Seen

On 2026-12-20, after a reboot, `lym machine start` on Neve reported `failed` because its `farm_server` start failed a probe:
`/proc/swaps lists the swap /swapfile; way forward: run sudo swapoff -a and remove what turns each swap on at boot`.
Neve serves no farm: it only uses septim as its farm, and the operator rules that Neve is never a farm for another machine.
Its 34 GB swap file is the machine's own setup and stays.

## Wanted

- `lym machine start` starts no farm server on a machine that serves no peer, and so runs no swap probe there.
- A machine start whose only failure is a part the machine does not use reports success.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F3 (class decision, severity LOW, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a9db22 -->
- Ruled by arbiter on 2026-12-20, on finding F3, at round 1 at Code-Bouncer of run machine-start-farm-on-non-farm: Accept the gap. The Goal covers only \`lym machine start\`, so \`lym peer start\`, the boot unit and \`lym peer approve\` stay as they are in this run, and the work goes to a follow-up note.
  Follow-up work outside the run, filed as the board note machine-start-fa-followup-a9db22 (Gate peer start and the boot unit on an accepted hub).
<!-- /lym:ruling arbiter-r1-a9db22 -->
