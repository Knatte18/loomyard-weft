## Goal

```markdown
## Seen (orch, 2026-12-06)

- On septim, `lym gate farm start` kept starting the installed `/var/lib/lymfarm/lymfarm` of 2026-12-05 21:25 (build 4d34a72b),
  whose start probe fails as the farm user with `fork/exec ... operation not permitted`.
  The hub's newest build (88a6a4cf, 2026-12-06 14:54) passed `--probe` there as the farm user, exit 0.
  The farm takes a new build only through the update path of a server that has dialled, and a server whose probe fails never dials,
  so a fixed build never reached the farm until the orch copied it in by hand; the farm then connected with 3 slots.
- `_bolt/.lym/farm/lymfarm-bin/` holds every farm build the hub ever made, about 150 files of 11 MB each (1.7 GB), never pruned.

## Decision (orch under full autonomy, 2026-12-06)

- `lym gate farm start` sends the caller's farm build to the farm machine before it starts the server,
  when the installed build differs and is not one the farm refused for this caller's build,
  so a farm whose installed build fails its probe takes a fixed build without a hand step.
- The hub keeps only the farm builds still in use (the current one and any a connected farm runs) and removes the rest.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - start-install-guard-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
