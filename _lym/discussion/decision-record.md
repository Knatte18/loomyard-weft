## Goal

```markdown
## Seen

This part was the second section of the `driver-settles-stops` entry, filed from the Sketch `self-healing-runs` (D6).
That run's decision record names only the driver part, its Describe row reported the arbiter part as not implemented,
and its landing would mark the whole entry done; the part is kept here so it is not lost.
The Sketch's record is at `git -C <hub>/loomyard-weft show archive/self-healing-runs/6ab80122505b:_lym/discussion/decision-record.md` (D6).

## Part

Takes: D6's Go and arbiter-stencil steps: `Eligibility` and `Stop` in `internal/arbiterstop/arbiterstop.go`, built in `arbiterstop.Check` from `NewReaders`;
the arbiter call in `internal/shedarbiter`; the stencil `contracts/stencils/loom/loom-template-arbiter.md`;
the Bouncer's escalation and accept paths in `internal/shedadapters/bouncer.go` and `readCirclingFile` and `recordAutoContinue` in `internal/shedadapters/circling.go`;
`circlingVerb` and `finalizeCirclingVerb` in `internal/loomcli/circling.go`; the fixer report's `deferred` disposition parsed by `internal/burlerengine/fixerreport.go`;
`dobbyengine.LookupAutonomy` from autonomy-unattended-level.

Delivers: Cause `budget` admitted; `arbiterstop.Stop` carrying the run's level, named in the arbiter's prompt;
the arbiter's `budget` rules in D6's order, with the one continue per segment read from the circling decision files and refused at the hard cap;
one board note for a deferred-findings accept at Code-Review and after, filed by the driver through a seam the loomcli driver wiring backs with `internal/boardengine`, with no board grant for the arbiter;
under `unattended` the Bouncer runs every perch as with `blocking_escalates`,
and neither the arbiter at any cause nor a Finalize fix-review accept lands a round with an open BLOCKING finding or a red gate.
The orch's side of D6, the hold and the role text, is built by orch-unattended-rules.

Exports: The `Autonomy` field on `arbiterstop.Stop`.

Packages: internal/arbiterstop (about 160 changed lines), internal/shedarbiter (about 90), internal/shedadapters (about 230), internal/sheddriver (about 160), internal/loomcli (about 150), contracts/stencils/loom (about 60).
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - unrecorded-decision-class-exemption-in-unattended-accept (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
