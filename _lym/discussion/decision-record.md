## Goal

```markdown
## Finding

From `docs/research/peer-machines-live-trial.md` (c854015eb) and the operator's session on 2026-12-19:

- `lym peer approve neve` on Septim printed a plain `ok` with `default_slots: 2` and approved Neve for no hub.
  Neve's first `--host farm` call was then refused: `septim accepts no work for hub ... from peer neve`.
  Only a second approve with `--hubs <url> --slots 8` let work through.
- Neither of the first two approves showed a pairing code or a prompt; the third, after a revoke, did.
- The approved slot count sizes the farm's slot pool (1c88a7589),
  so a default of 1 or 2 slots would silently cut a farm that ran 8 gates to 1 or 2.
- There is no `lym version` verb, which every machine check of a peer trial reaches for.

## Change

- An approve that names no hub, at a terminal, lists the hubs the peer's offer names and asks which to admit, all by default;
  off a terminal it refuses, naming `--hubs`.
  A re-approve that would leave a peer with no hub refuses the same way.
- An approve with no `--slots` takes the machine's own slot capacity, the figure the farm sized its pool from before the peer link,
  and prints it in the prompt; record the chosen figure as a decision.
- Every approve shows the pairing code and asks for the yes, first approve and re-approve alike.
- Add `lym version`, printing the build and the release serial the machine holds.
- Prove each with rows in the existing table tests of `internal/peercli`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Approve's default slots: shown and confirmed, never silent

Decision: With no --slots, approve takes the machine's retired gate.farm.slots when a machine file still holds it, else the largest gate.slots over this machine's live hubs (57cbf65b5), else the thread default. The interactive approve shows that figure and the operator confirms it with Enter or types another; an approve with no terminal and no --slots is refused and names --slots. lym version lives in its own module internal/versioncli with its own table test, per PATTERN-cli-cobra. With no --hubs, the empty answer takes every listed hub except those the record lists as declined with the same packages.

Rationale: Every source of a default can still be 1 or 2 and silently cut a farm that ran 8 gates, which the finding forbids; showing the figure for confirmation and refusing a silent non-interactive default closes that, and the retired setting is the figure the farm actually ran on. One Command() subtree per module is the repository's CLI pattern. Not re-admitting a declined hub keeps the operator's earlier answer.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - readmitted-declined-hub-loses-packages (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
