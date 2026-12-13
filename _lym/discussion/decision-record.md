## Goal

```markdown
## Seen

On 2026-12-11 tented-verbs-via-broker finished its plan and parked at Dependency-Await, waiting on strand-broker-daemon, which was still running.

- Batten failed at Run-Shed with `settle: orch` and asked the orch to wait, resume elsewhere or cancel.
  The orch answered wait on the stop mail, yet after 10 minutes the dobby chased it with "nothing settled it", since no verb records a wait.
- The dobby then noticed the run parked at Dependency-Await with its driver strand dead, and handed on the piecer stop with:
  `the piecer's verdict does not read: yaml: line 3: mapping values are not allowed in this context`.
  The message comes from `handOnPiecerStop` in `internal/dobbyengine/piecer.go`.

## Fixes

- A park at Dependency-Await is the expected state of a run whose dependencies are in flight, which the dobby resumes on its own.
  Batten yields on it rather than failing, and the dobby neither raises it as a halt nor chases it.
- The piecer's verdict file carries an unquoted value with a colon on its third line.
  Quote or block-scalar the free-text fields the piecer writes, or have its reader say which field failed,
  so a verdict never falls through to the orch on a format slip.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - piecer-fallback-keeps-yaml-syntax (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
