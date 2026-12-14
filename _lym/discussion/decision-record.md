## Goal

```markdown
## Seen

Under `beam.triage_cadence: immediate` each covered note goes to triage the moment it is filed.
An intake pass over the hub's GitHub issues files one note per issue, so under `immediate` each would be triaged on its own line,
and under `batch` the notes split across lines as the pass runs.
On 2026-12-14 a bug note the intake agent filed at 08:57:53Z, under `batch` with `beam.triage_quiet_min` 5,
reached no triage line in the next 40 minutes: it waited as if a run in flight had filed it.

## Idea

The hub runs `immediate`, so a note the operator, the orch or a run files is triaged at once (operator, 2026-12-14).
The notes an intake pass files are the exception:
they wait until the intake agent concludes, then go to triage together as one line, at once, under every cadence but `off`.
The same holds for a driver run or any other agent that files notes in a burst:
its notes go as one line once it ends.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - every-run-note-waits-under-immediate (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-06091a -->
- Ruled by arbiter on 2026-12-14, on finding F2, at round 1 at Code-Bouncer of run triage-intake-note-quiet: Option (b), narrowing the wait. Under the board entry's dated operator line, an ordinary run's note goes to triage at once under immediate. Only a filer task whose run profile is driver (runprofile.DriverProfile) sets FiledByRun and FilerInFlight and waits for that run. Read the profile from the filer's board entry, falling back to the recipe's default profile, or from the run's own usage record. The intake agent's notes still wait for its conclusion. Update the tests, docs/overview.md, README.md, contracts/orchrole/role-triage.md and the beam-triage-filer-wait flag text so that they say only a driver run's notes wait.
<!-- /lym:ruling arbiter-r1-06091a -->
