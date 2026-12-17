## Goal

```markdown
## Seen

Found in `docs/research/area-trial-sandboxes-round-3.md`.
On the one-repository hub `sbone` the operator approved the host git policy at 20:12:49 UTC,
and the writer's `git commit` at 20:18:56 was still refused at 20:18:58:
`lym tenter: namespaces was enforced when config /home/knatte/.local/state/lym/tenter-git/d681b0d4 was approved and is missing now; run tenter approve`,
under the headline that the policy `is missing or not approved`.
A no-op start under the same policy from the orch's pane passed at 20:19:16.
Why the namespaces layer was missing for the commit is not established.
The headline also points at the wrong repair for this case, since the policy was installed and approved.

## What to build

Establish why the host git start of a brokered commit found the namespaces layer missing
while a start from a pane under the same policy had it, and fix that cause.
The refusal for a layer that is missing now under an approved policy names that case and its repair,
and does not say the policy is missing or not approved.

The shipped policy is not widened and no layer the approval enforced is dropped to make the commit pass.
`lym` installs and approves no policy itself; the approval stays the operator's.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - tenter-probe-cause-worked-around (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-6eea60 -->
- Ruled by arbiter on 2026-12-17, on finding F1, at round 1 at Code-Bouncer of run tenting-approved-policy-refused: The gap is accepted. Starting tenter again in the starts lym waits on, when its binary was replaced during the start, meets the Goal's "fix that cause" for the brokered commit within this repository. The probe's dependence on the binary's path, which also exposes pane launches and revivals, is left to the follow-up.
  Follow-up work outside the run, filed as the board note tenting-approved-followup-6eea60 (tenter namespaces probe survives a replaced binary).
<!-- /lym:ruling arbiter-r1-6eea60 -->
