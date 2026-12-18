## Goal

```markdown
Bump the tenter module in go.mod to the release that carries ten:namespaces-probe-replaced-binary.
That fix makes tenter's namespaces probe independent of its binary's path, so a pane start launched or revived through Confinement.Argv (internal/claudecli/machine.go) is no longer refused while an install renames a new lym over the running one.
Decided on run tenting-approved-followup-6eea60 (option a): the fix lives in tenter, and loomyard only bumps the module.
The tenter release tag is the operator's call; ten:orch mails the version once tagged.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): No test seam: the fix is the tenter v0.11.0 bump

Decision: The fix is the tenter module bump from v0.10.0 to v0.11.0 in go.mod and go.sum alone. The red-first gate may pass on base: no loomyard code changes, and the red-first overlay cannot separate the new tenter's probe from the base. The flipped subtest AnUnlinkedOrReplacedBinaryStartsWithEveryLayer stays as the proof on the branch head.

Rationale: The probe fix lives in tenter (ten:namespaces-probe-replaced-binary, released as v0.11.0); loomyard holds no defect of its own, so no loomyard test can fail on base.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - replaced-binary-restart-removal-out-of-scope (class decision, severity MEDIUM, open in rounds 1)
  - tent-git-writes-background-stale-retry (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-0c96ac -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 1 at Code-Bouncer of run tenter-bump-probe-fix: Keep the removal of StartThroughReplacement, replacedBinaryStarts, the runCheck/runCheckOnce split and the gitexec startOnce wrapper. It was a stopgap for the tenter probe defect that v0.11.0 fixes, and the record's "no loomyard code changes" refers to the probe fix, not to removing that stopgap.
<!-- /lym:ruling arbiter-r1-0c96ac -->
