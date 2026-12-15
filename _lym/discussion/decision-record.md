## Goal

```markdown
## Seen

On Neve, `lym gate farm pair` on the lyt hub, with `gate.farm.ssh` empty, refused:
"gate.farm.ssh is empty, and no farm machine this machine is paired with records its SSH destination".
Yet `~/.local/state/lym/farm-machines/100.106.191.82-2222/machine.json` records a pairing with keys and packages for two hubs.
The record holds no SSH destination field; only its directory name carries host and port.
The same call with `--ssh ssh://lymfarm@100.106.191.82:2222` paired at once, the farm already trusting the key (2026-12-15).

## Idea

Record the destination in `machine.json` at each pairing, and read it there, or from the directory name for a record that lacks it,
so a second hub on a paired machine pairs without `--ssh`, as the verb's help promises.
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
  - farmdoc-package-doc-stale-keeps (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7dcd6c -->
- Ruled by arbiter on 2026-12-15, on finding F3, at round 1 at Code-Bouncer of run farm-pair-finds-machine-dest: Accept the gap; a name-derived destination for an older alias-paired record drops the alias's ssh settings, but the probe names the untrusted key and \`--ssh <alias>\` restores it, and the goal asks for the name fallback.
<!-- /lym:ruling arbiter-r1-7dcd6c -->

<!-- lym:ruling parent-2c0e76 -->
- Ruled by parent on 2026-12-15, on finding F3: Accept the gap: a destination read from the record's name uses this machine's ssh settings for that host and port; the pairing's probe names an untrusted key, and --ssh <alias> restores an alias pairing.
<!-- /lym:ruling parent-2c0e76 -->
