## Goal

```markdown
On a busy hub `beam dobby` works in bursts of about 1.2 CPU-s every 7 s, 16 % of a CPU with its children.
One run listing with four runs and two leftover pairs took 1.84 CPU-s and 31 `git` processes.
Every watched change makes a tick judge every run again, load `board.json` several times and open new go-git handles (`gitrepo.New` per read).

Fix idea: judge again only the runs whose files or refs changed, and reuse one repository handle and one board read per tick. Profile first to split the cost.

Evidence: `docs/research/hub-services-cpu-profile.md`.

Since `ce54d6a2f` a tick also runs when a pass the dobby spawned exits, besides watched changes and the probe timer; the design counts that wake.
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
  - F2 (class decision, severity LOW, open in rounds 2)
  - repo-handle-reuse-deferred (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
