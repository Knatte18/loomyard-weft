## Goal

```markdown
## What was seen

`lym gate farm pair` pairs one hub with a farm:
it writes a per-hub `.lym/farm/lymfarm-setup.cmd`, which the operator runs on the farm host by hand.
A second hub on the same machine needs its own script run on the farm host again,
though what the farm host must trust is the same for both: one SSH key per machine.
The per-hub parts, the farm token, the listen address and the packages, could travel over that SSH link.

## Idea

Pair once per host machine:
the farm host trusts the machine's SSH key once, through one setup script run by hand.
A new hub on a paired machine reuses that pairing and sets up its own token, listener and packages over SSH,
with no new script on the farm host.
`docs/gate-farm.md` then describes the per-machine pairing and the per-hub step.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - packages-over-ssh-departure-trailer-missing (class scope, severity MEDIUM, open in rounds 1)
  - root-paired-move-doc-describes-refused-start (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
