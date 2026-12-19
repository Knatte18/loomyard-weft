## Goal

```markdown
## Seen

With passes running inside the dobby (`dobby-runs-in-process`), the dobby starts in the hub root, so `InstallNetworkGate` installs no gate.
A hub-wide pause, a run's pause, an adopt's Bolt hold and a hibernate refuse a new pass, but a running pass's own git and GitHub calls go on, unmarked as in flight.
A gate on the whole dobby process was tried and backed out: it holds the dobby's catch-up under a hibernate's own pause, which only the hibernate carrier, run after the catch-up, lifts.

## Idea

Carry the pass's slug and context on the call's context, and have `pauserecord.Network` and `Admit` read it before the installed gate's slug,
through the `gitexec`, `githubclient`, `gitrepo` and `fabricengine` callers.
The gate wait ends when the pass's context ends, so a cancel frees a held pass, and the dobby's own loop stays ungated.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - pass-gate-narrowing-unaccepted (class decision, severity MEDIUM, open in rounds 1, 2)
  - takeovers-handover-drops-context (class scope, severity MEDIUM, open in rounds 1, 2)
  - unrun-tierpurity-test-unnamed (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-ed4690 -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 1 at Code-Bouncer of run dobby-pass-pause-gate: Accept the narrowing as a gap and keep the code as it is. The board task dobby-pass-gate-remaining-calls already carries the pass's board sync, records push, owner pre-flight pull, machine registration and pre-wiring claim, so this run does no further work on F1.
  Follow-up work outside the run, filed as the board note dobby-pass-pause-followup-ed4690 (Carry an in-process pass's gate to its Land pull, review fetch, bench archive pushes and gone-pair reconcile).
<!-- /lym:ruling arbiter-r1-ed4690 -->

<!-- lym:ruling arbiter-r2-1c5724 -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 2 at Code-Bouncer of run dobby-pass-pause-gate: Keep the code as it is and accept the narrowing of the pass gate to the catch-up and verdict fetches as a gap, as ruling arbiter-r1-ed4690 decided; the remaining calls are carried by board task dobby-pass-gate-remaining-calls and note dobby-pass-pause-followup-ed4690, so the finding is closed with no fixer work.
<!-- /lym:ruling arbiter-r2-1c5724 -->
